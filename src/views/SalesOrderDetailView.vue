<script setup>
import { onMounted, onUnmounted, ref, computed, watch, inject, nextTick } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { supabase } from '@/lib/supabase'
import { getDetailSo } from '@/lib/accurateProxy'

// UI Components
import {
  Table, TableBody, TableCell, TableHead, TableHeader, TableRow
} from '@/components/ui/table'
import { Button } from '@/components/ui/button'
import { Badge } from '@/components/ui/badge'
import { Card, CardHeader, CardTitle, CardContent, CardDescription } from '@/components/ui/card'
import { Separator } from '@/components/ui/separator'
import { Progress } from '@/components/ui/progress'
import { Switch } from '@/components/ui/switch'
import {
  Sheet, SheetContent, SheetHeader, SheetTitle, SheetDescription
} from '@/components/ui/sheet'
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'
import {
  Loader2, Calendar, MapPin, Truck, Building2, ArrowLeft,
  Edit, CheckCircle2, Clock, Anchor, Factory, FileText, 
  PackageCheck, Share2, Info, ExternalLink, Package, Hourglass, 
  Layers, AlertCircle, Download, AlertTriangle, ShoppingCart, Paperclip,
  ChevronDown, ChevronUp, Plane, Box, Copy, Search, UploadCloud, FileSpreadsheet, Mail, Bell, RefreshCw, Eye, X, Maximize2,
  Film, Music, FileCode, Check, Trash2, ClipboardCheck, Printer,
  MessageSquare, MessageCircle, Send, AtSign, Tag, CornerDownRight, Reply,
  PackageSearch, Sparkles, Boxes, Globe, ArrowRightLeft,
  Bold, Italic, Underline, Strikethrough, Highlighter, List, ListOrdered, Quote, Code, Link as LinkIcon, Eraser
} from 'lucide-vue-next'

const route = useRoute()
const router = useRouter()
const routeId = route.params.soNumber
const resolvedSoId = ref(null)

// --- 1. STATE MANAGEMENT ---
const soDetail = ref(null)
const shipmentList = ref([])

const userRole = inject('userRole')
const allowedModules = inject('allowedModules')

const canWrite = computed(() => {
  return userRole?.value === 'ADMIN' || allowedModules?.value?.includes('sales-orders:write')
})
const activityLogs = ref([])  // Activity log untuk tracking siapa melakukan apa
const currentUser = ref(null) // User yang sedang login
const isLoading = ref(true)
const loadingProgress = ref(0) // Progress bar 0-100
const loadingMessage = ref('Memuat data HSO...') // Pesan loading
const isSubmitting = ref(false)
const isModalOpen = ref(false)
const isSyncing = ref(false) // State untuk sync HPO dari PO

const handleBack = () => {
  if (window.history.length > 1) {
    router.back()
  } else {
    router.push('/sales-orders')
  }
}
const isHpoSyncing = ref(false) // State khusus untuk HPO sync
const isHdoSyncing = ref(false) // State khusus untuk HDO sync
const isAddingToCart = ref(null)
const syncProgress = ref(0) // Progress sync HPO 0-100
const hpoMapping = ref({}) // Mapping item_code -> HPO number dari Accurate PO
const hpoDetails = ref([]) // Full PO details with quantities
const forwarderTrackingList = ref([]) // Multi-schedule tracking data from raw_forwarder_tracking
const receiveItemDetails = ref([]) // Receive Item details for linking HRI
const allSiblingPoItems = ref([]) // Sibling PO items across all HSOs sharing linked HPOs (for Smart FIFO allocation)
const hdoMapping = ref({}) // Mapping item_code -> HDO number dari Accurate DO
const uniqueTrackingCode = ref(null)
const linkedHpbs = ref([])
const isLinkCopied = ref(false)
const isSoNumberCopied = ref(false)
const errorMessage = ref(null)
const isAccurateDegraded = ref(false)

const cartItems = ref([])

// Global Matching Helpers for HPO and SKU
const isHpoMatch = (dbHpo, excelHpo) => {
  const normalize = (s) => String(s || '').trim().toLowerCase().replace(/[^a-z0-9]/g, '').replace(/0/g, 'o')
  const d = normalize(dbHpo)
  const e = normalize(excelHpo)
  if (!d || !e) return false
  if (d === e) return true
  if (d.includes(e) || e.includes(d)) return true
  return false
}

const isItemMatch = (dbItem, excelItem) => {
  if (!dbItem || !excelItem) return false
  const d = String(dbItem || '').trim().toLowerCase().replace(/[\s\-\.]/g, '')
  const e = String(excelItem || '').trim().toLowerCase().replace(/[\s\-\.]/g, '')
  if (!d || !e) return false
  return d === e || d.includes(e) || e.includes(d)
}

// Helper to normalize HSO string for matching (e.g. 'HSO/26/08/0012' -> 'HSO26080012')
const normalizeHso = (val) => {
  if (!val) return ''
  return String(val).toUpperCase().replace(/[^A-Z0-9]/g, '')
}

// Helper to extract prefix, year, month, and sequence number (e.g. 'HSB/26/11/01' -> { prefix: 'HSB', year: 26, month: 11, num: 1 })
const parseOrderComponents = (str) => {
  if (!str) return null
  const m = String(str).match(/^([A-Za-z]+)[\/\-](\d{2})[\/\-](\d{1,2})[\/\-](\d+)$/)
  if (!m) return null
  return {
    prefix: m[1].toUpperCase(),
    year: parseInt(m[2], 10),
    month: parseInt(m[3], 10),
    num: parseInt(m[4], 10)
  }
}

// Helper to generate candidate SO numbers with standard Accurate zero-padding (e.g. HSB-26-11-01 -> HSB/26/11/0001)
const generateOrderNumberCandidates = (str) => {
  const parsed = parseOrderComponents(str)
  if (!parsed) return [str.replace(/-/g, '/')]
  
  const { prefix, year, month, num } = parsed
  const yStr = String(year).padStart(2, '0')
  const mStr = String(month).padStart(2, '0')
  
  const prefixes = [prefix]
  if (prefix === 'HSB') prefixes.push('HSO')
  else if (prefix === 'HSO') prefixes.push('HSB')
  
  const candidates = []
  prefixes.forEach(p => {
    // 4-digit padding (Accurate standard: e.g. 0001)
    candidates.push(`${p}/${yStr}/${mStr}/${String(num).padStart(4, '0')}`)
    // 3-digit padding (e.g. 001)
    candidates.push(`${p}/${yStr}/${mStr}/${String(num).padStart(3, '0')}`)
    // 2-digit padding (as input: 01)
    candidates.push(`${p}/${yStr}/${mStr}/${String(num).padStart(2, '0')}`)
    // Raw digit (e.g. 1)
    candidates.push(`${p}/${yStr}/${mStr}/${num}`)
  })
  
  return Array.from(new Set(candidates))
}

// Helper to extract clean numeric ID
const extractNumericId = (obj) => {
  if (!obj) return null
  const raw = obj.id_database ?? obj.id ?? obj.so_id
  if (raw !== undefined && raw !== null && !isNaN(Number(raw)) && Number(raw) > 0) {
    return parseInt(raw, 10)
  }
  return null
}

// Helper: Extract sequence numbers for natural FIFO comparison of HSO numbers
function parseHsoSeq(hsoStr) {
  if (!hsoStr) return { year: 99, month: 99, num: 999999 }
  const match = String(hsoStr).match(/(\d{2})[\/\-](\d{1,2})[\/\-](\d+)/)
  if (match) {
    return {
      year: parseInt(match[1]) || 0,
      month: parseInt(match[2]) || 0,
      num: parseInt(match[3]) || 0
    }
  }
  return { year: 99, month: 99, num: 999999 }
}

// Check if a note or extracted HSO string matches target HSO
const isHsoNoteMatch = (noteOrHso, targetHso) => {
  if (!noteOrHso || !targetHso) return false
  const nTarget = normalizeHso(targetHso)
  const nNote = normalizeHso(noteOrHso)
  if (!nTarget || !nNote) return false
  if (nNote === nTarget) return true

  // Parse sequence numbers to ensure exact number comparison (prevent '17' matching '173')
  const tSeq = parseHsoSeq(targetHso)
  if (tSeq.num < 999999) {
    const regex = /(?:HSO[\/\-]?)?(\d{2})[\/\-](\d{1,2})[\/\-](\d+)(?!\d)/gi
    let match
    while ((match = regex.exec(String(noteOrHso))) !== null) {
      const year = parseInt(match[1]) || 0
      const month = parseInt(match[2]) || 0
      const num = parseInt(match[3]) || 0
      if (year === tSeq.year && month === tSeq.month && num === tSeq.num) {
        return true
      }
    }
  }

  // Exact target with word/digit boundary check
  const targetNoPrefix = nTarget.replace(/^HSO/, '')
  if (targetNoPrefix) {
    const boundaryRegex = new RegExp(`(?:^|[^0-9])${targetNoPrefix}(?:[^0-9]|$)`)
    if (boundaryRegex.test(nNote)) return true
  }

  return false
}

// Extract HSO number from text / detail notes
const extractHsoFromNote = (note) => {
  if (!note) return null
  const match = String(note).match(/(HSO[\/\-][\w\d\/\-]+)/i)
  return match ? match[1].trim() : null
}

const compareHsoFifo = (hsoA, hsoB) => {
  const a = parseHsoSeq(hsoA)
  const b = parseHsoSeq(hsoB)
  if (a.year !== b.year) return a.year - b.year
  if (a.month !== b.month) return a.month - b.month
  return a.num - b.num
}

const fetchCartItems = async () => {
  if (!soDetail.value) return
  try {
    const { data, error } = await supabase
      .from('purchase_cart')
      .select('item_code, qty_to_order, is_crosschecked')
      .eq('so_id', String(soDetail.value.id))
    if (!error) {
      cartItems.value = data || []
    }
  } catch (err) {
    console.error('Error fetching cart items:', err)
  }
}

const isInCart = (itemCode) => {
  return cartItems.value.some(c => c.item_code === itemCode)
}

const hasHpb = (itemCode) => {
  return linkedHpbs.value.some(h => h.itemCode === itemCode)
}

const needsOrdering = (item) => {
  if (isDisplayedFullyShipped(item)) return false
  if (item.qty_to_order > 0) {
    const hpoEntries = getHpoEntries(item)
    if (hpoEntries.length > 0) {
      const totalPo = hpoEntries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0)
      return totalPo < item.qty_to_order
    }
    return true
  }
  return false
}

const addToPurchaseCart = async (item) => {
  if (!soDetail.value) return
  isAddingToCart.value = item.code
  
  try {
    let qty = item.qty_to_order || 0
    const hpoEntries = getHpoEntries(item)
    if (hpoEntries.length > 0) {
      const totalPo = hpoEntries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0)
      if (totalPo < item.qty_to_order) {
        qty = item.qty_to_order - totalPo
      }
    }
    
    if (qty <= 0) {
      alert("Kuantitas rencana pembelian tidak valid atau sudah terpenuhi.")
      isAddingToCart.value = null
      return
    }

    const { error } = await supabase
      .from('purchase_cart')
      .upsert({
        so_id: String(soDetail.value.id),
        so_number: soDetail.value.number,
        company_name: soDetail.value.client,
        item_code: item.code,
        item_name: item.name,
        qty_to_order: qty,
        notes: '',
        is_crosschecked: false,
        updated_at: new Date().toISOString()
      }, { onConflict: 'so_id,item_code' })

    if (error) throw error
    alert(`Berhasil memasukkan item "${item.code}" ke keranjang pembelian!`)
    await fetchCartItems()
  } catch (err) {
    console.error(err)
    alert("Gagal memasukkan ke keranjang: " + err.message)
  } finally {
    isAddingToCart.value = null
  }
}

const copySoNumber = () => {
  if (soDetail.value?.number) {
    navigator.clipboard.writeText(soDetail.value.number)
    isSoNumberCopied.value = true
    setTimeout(() => {
      isSoNumberCopied.value = false
    }, 2000)
  }
}

const copiedSku = ref(null)
const copySku = (sku) => {
  if (sku) {
    navigator.clipboard.writeText(sku)
    copiedSku.value = sku
    setTimeout(() => {
      if (copiedSku.value === sku) {
        copiedSku.value = null
      }
    }, 2000)
  }
}

const copiedPartNumber = ref(null)
const copyPartNumber = (code) => {
  if (!code) return
  navigator.clipboard.writeText(code).then(() => {
    copiedPartNumber.value = code
    setTimeout(() => { copiedPartNumber.value = null }, 2000)
  })
}

const copiedRowCode = ref(null)
const copyPurchaseRow = (item) => {
  const text = `${item.code}\t${item.name}\t${item.order_suggestion}`
  navigator.clipboard.writeText(text).then(() => {
    copiedRowCode.value = item.code
    setTimeout(() => { if (copiedRowCode.value === item.code) copiedRowCode.value = null }, 2000)
  })
}

const isAllPurchaseCopied = ref(false)
const copyAllPurchaseRows = () => {
  const rows = itemsToPurchase.value.map(i => `${i.code}\t${i.name}\t${i.order_suggestion}`).join('\n')
  navigator.clipboard.writeText(rows).then(() => {
    isAllPurchaseCopied.value = true
    setTimeout(() => { isAllPurchaseCopied.value = false }, 2000)
  })
}
// Helper: Generate unique code for tracking link
const generateUUID = () => {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
    const r = Math.random() * 16 | 0
    const v = c === 'x' ? r : (r & 0x3 | 0x8)
    return v.toString(16)
  })
}
const syncMessage = ref('Sinkronisasi data...') // Pesan sync dynamic

const selectedItemCodes = ref([]) 
const isBulkMode = ref(false)    
const selectedItem = ref(null)    
const selectedTargetStatus = ref('') 

// --- STATE: RENCANA PENGIRIMAN (PENYIAPAN GUDANG) ---
const isPickingModalOpen = ref(false)
const isCopiedWaText = ref(false)
const isSavingPickingPlan = ref(false)
const pickingPlan = ref({
  planDate: new Date().toISOString().slice(0, 10),
  notes: '',
  items: []
})

const totalPickingQty = computed(() => {
  return (pickingPlan.value.items || []).reduce((sum, it) => sum + (Number(it.qty_pick) || 0), 0)
})

// State Toggle
const isPurchaseExpanded = ref(false) 
const expandedDocNo = ref(null)

// --- KONFIGURASI STATUS ---
// Simplified: Pending dan Order ke Principle otomatis dari Accurate
const statusOptions = [
  { value: 'Follow up with our forwarder', label: 'Barang Ready (Ex-Works)', type: 'date', placeholder: 'Ex Work Date', dateLabel: 'Ex Work Date' },
  { value: 'ETA Port JKT', label: 'Sedang Transit (ETA JKT)', type: 'date', placeholder: 'Eta Port Date', dateLabel: 'ETA Port' },
  { value: 'Already in siemens Warehouse', label: 'Tiba di Gudang Dunex', type: 'date', placeholder: 'Date', dateLabel: 'Tiba Dunex' },
  { value: 'Already in Hokiindo Raya', label: 'Tiba di Gudang Hokiindo', type: 'date', placeholder: 'Date', dateLabel: 'Tiba Hokiindo' }
]

const getLocalDate = () => {
  const date = new Date()
  const offset = date.getTimezoneOffset()
  const localDate = new Date(date.getTime() - (offset * 60 * 1000))
  return localDate.toISOString().split('T')[0]
}

const formStatus = ref({
  step: '', hpo: '', hdo: '', date: getLocalDate(), notes: '', admin_notes: ''
})

// Auto Reset Logic
watch(selectedTargetStatus, (newVal) => {
  if (newVal === 'Pending Process') {
    formStatus.value.hpo = ''
    formStatus.value.hdo = ''
    formStatus.value.date = getLocalDate()
    formStatus.value.notes = ''
  }
})


const itemSearchQuery = ref('')
const itemStatusFilter = ref('ALL')

const filteredItems = computed(() => {
  if (!soDetail.value || !soDetail.value.items) return []
  return soDetail.value.items.filter(item => {
    // 1. Search filter
    const query = itemSearchQuery.value.trim().toLowerCase()
    if (query) {
      const codeMatch = item.code && item.code.toLowerCase().includes(query)
      const nameMatch = item.name && item.name.toLowerCase().includes(query)
      const noteMatch = item.admin_note && item.admin_note.toLowerCase().includes(query)
      const logisticsNoteMatch = item.logistics_note && item.logistics_note.toLowerCase().includes(query)
      if (!codeMatch && !nameMatch && !noteMatch && !logisticsNoteMatch) return false
    }
    
    // 2. Status filter
    if (itemStatusFilter.value === 'ALL') return true
    
    const statusText = getRowStatus(item).text || ''
    
    if (itemStatusFilter.value === 'HOLD') {
      return item.logistics_status === 'Hold by Customer' || statusText === 'HOLD BY CUSTOMER'
    }
    if (itemStatusFilter.value === 'NEED_ORDER') {
      return needsOrdering(item) || statusText.includes('HPB:') || statusText.includes('DI KERANJANG') || statusText.includes('PERLU DIPESAN') || statusText.includes('KURANG DIPESAN')
    }
    if (itemStatusFilter.value === 'ORDERED') {
      const isOrdered = statusText === 'SUDAH DIPESAN' || statusText === 'KELEBIHAN DIPESAN' || getHpoEntries(item).length > 0 || !!item.logistics_hpo
      return isOrdered
    }
    if (itemStatusFilter.value === 'IN_TRANSIT') {
      return hasAnyShipmentStatus(item, 'Follow up with our forwarder') || 
             hasAnyShipmentStatus(item, 'ETA Port JKT') || 
             hasAnyShipmentStatus(item, 'Already in siemens Warehouse') ||
             ['Follow up with our forwarder', 'ETA Port JKT', 'Already in siemens Warehouse'].includes(item.logistics_status)
    }
    if (itemStatusFilter.value === 'READY') {
      if (getDisplayedQtyRemaining(item) <= 0) return false
      const isStock = item.qty_to_order === 0 || getNoteType(item.admin_note) === 'stock'
      const isArrivedHokiindo = isItemArrivedAtHokiindo(item) || hasAnyShipmentStatus(item, 'Already in Hokiindo Raya') || item.logistics_status === 'Already in Hokiindo Raya'
      return isStock || isArrivedHokiindo || statusText === 'MENUNGGU PENGIRIMAN' || statusText === 'SIAP DIKIRIM'
    }
    if (itemStatusFilter.value === 'PARTIAL') {
      return getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) > 0
    }
    if (itemStatusFilter.value === 'SHIPPED') {
      return isDisplayedFullyShipped(item) || (getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) === 0)
    }
    
    return true
  })
})

const isAllSelected = computed(() => {
    if (filteredItems.value.length === 0) return false
    const activeItems = filteredItems.value.filter(i => !isDisplayedFullyShipped(i))
    return activeItems.length > 0 && activeItems.every(i => selectedItemCodes.value.includes(i.code))
})

// --- COMPUTED: PURCHASING (Saran Order) ---
const itemsToPurchase = computed(() => {
    if (!soDetail.value || !soDetail.value.items) return []
    return soDetail.value.items.map(item => {
        if (needsOrdering(item)) {
            const hpoEntries = getHpoEntries(item);
            let finalSuggestion = item.qty_to_order;
            if (hpoEntries.length > 0) {
                const totalPo = hpoEntries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0);
                finalSuggestion = Math.max(0, item.qty_to_order - totalPo);
            }
            return { ...item, order_suggestion: finalSuggestion };
        }
        return null;
    }).filter(item => item !== null)
})

// --- COMPUTED: RIWAYAT DOKUMEN ---
// groupedShipments logic has been moved down below getHpoEntries
// --- HELPER UNTUK PARSING NOTE ---
const extractProjectFromText = (text) => {
  if (!text) return null
  const str = String(text)
  const regex = /pro(?:ject|yek)\s*[:\-]?\s*(.*?)(?=\s*(?:>|status|\n|$))/i
  const match = str.match(regex)
  if (match && match[1] && match[1].trim()) {
    return match[1].replace(/[\s\-]+$/, '').trim()
  }
  return null
}

const parseStockFromNote = (note) => {
    if (!note) return { qty: 0, isReady: false, hasInfo: false };
    const lower = note.toLowerCase();
    
    // No stock / kosong / indent
    if (lower.includes('no stock') || lower.includes('non stock') || lower.includes('kosong') || lower.includes('indent')) {
        return { qty: 0, isReady: false, hasInfo: true };
    }
    
    // Cek apakah ada angka setelah stock/stok
    const match = lower.match(/(?:stock|stok|sisa)\s*[:.]?\s*(\d+)/);
    if (match) {
        // Ada angka = stock sebagian
        return { qty: parseInt(match[1]), isReady: false, hasInfo: true };
    }
    
    // Jika ada kata stock/stok/ready tapi TIDAK ada angka = ready stock
    if (lower.includes('stock') || lower.includes('stok') || lower.includes('ready')) {
        return { qty: 999999, isReady: true, hasInfo: true }; 
    }
    
    
    return { qty: 0, isReady: false, hasInfo: false};
}

const getNoteType = (note) => {
    if (!note) return 'unknown'
    const n = note.toLowerCase()
    if (n.includes('no stock')) return 'no_stock'
    if (n.includes('stock')) return 'stock' // must check after no stock
    return 'unknown'
}

const formatDateSimple = (dateStr) => {
    if (!dateStr) return '';
    if (String(dateStr).toLowerCase().includes('waiting')) return 'Waiting for confirmation';
    const date = new Date(dateStr);
    if (isNaN(date.getTime())) return String(dateStr);
    const day = String(date.getDate()).padStart(2, '0');
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const year = date.getFullYear();
    return `${day}/${month}/${year}`;
}

const getVisualStatus = (shipment) => {
    if (!shipment || Object.keys(shipment).length === 0) return 'Pending Process'
    if (shipment.current_status === 'Hold by Customer') return 'Hold by Customer'
    if (shipment.current_status === 'Already in Hokiindo Raya') return 'Already in Hokiindo Raya'
    if (shipment.current_status === 'Already in siemens Warehouse') return 'Already in siemens Warehouse'
    if (shipment.current_status === 'ETA Port JKT') return 'ETA Port JKT'
    if (shipment.current_status === 'Follow up with our forwarder') return 'Follow up with our forwarder'
    
    // Fallbacks based on recorded dates if current_status is empty or unknown
    if (shipment.hokiindo_date) return 'Already in Hokiindo Raya'
    if (shipment.dunex_date) return 'Already in siemens Warehouse'
    if (shipment.eta_date) return 'ETA Port JKT'
    if (shipment.exwork_date || shipment.exwork_waiting) return 'Follow up with our forwarder'
    return 'Pending Process'
}

const getVisualStatusDate = (shipment) => {
    if (!shipment) return ''
    const status = getVisualStatus(shipment)
    if (status === 'Already in Hokiindo Raya') return formatDateSimple(shipment.hokiindo_date || shipment.status_date || shipment.dunex_date)
    if (status === 'Already in siemens Warehouse') return formatDateSimple(shipment.dunex_date || shipment.status_date)
    if (status === 'ETA Port JKT') return formatDateSimple(shipment.eta_date || shipment.status_date)
    if (status === 'Follow up with our forwarder') {
      if (shipment.exwork_waiting) return 'Waiting for confirmation'
      return formatDateSimple(shipment.exwork_date || shipment.status_date)
    }
    return ''
}

import * as XLSX from 'xlsx'

const exportToExcel = () => {
    if (itemsToPurchase.value.length === 0) return alert("Tidak ada barang yang perlu dipesan.");
    
    const hsoNumber = soDetail.value?.number || '-';
    const customerName = soDetail.value?.client || '-';

    const dataToExport = itemsToPurchase.value.map(item => ({
        "No HSO": hsoNumber,
        "Nama PT": customerName,
        "Kode Produk": item.code,
        "Nama Produk": item.name,
        "Total Order (SO)": item.qty_order,
        "Stock Gudang": item.parsed_stock_qty || 0,
        "SARAN ORDER (QTY)": item.order_suggestion,
        "Catatan Admin": item.admin_note || '-',
    }));

    const ws = XLSX.utils.json_to_sheet(dataToExport);
    
    // Auto-size columns
    const colWidths = [
      { wch: 15 }, // No HSO
      { wch: 30 }, // Nama PT
      { wch: 20 }, // Kode Produk
      { wch: 50 }, // Nama Produk
      { wch: 15 }, // Total Order
      { wch: 15 }, // Stock Gudang
      { wch: 20 }, // SARAN ORDER
      { wch: 40 }, // Catatan
    ];
    ws['!cols'] = colWidths;

    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Saran Order");
    
    const safeSoNumber = (soDetail.value.number || 'SO').replace(/[\/\\]/g, '_');
    XLSX.writeFile(wb, `ORDER_LIST_${safeSoNumber}.xlsx`);
}

const exportReminderExcel = () => {
    if (!soDetail.value || !soDetail.value.items) return;
    
    const reminderItems = [];
    
    soDetail.value.items.forEach(item => {
        // Skip items that do not need to be ordered (stock is ready / Menunggu Pengiriman)
        if (!item.qty_to_order || item.qty_to_order <= 0) return;
        // Skip items yang sudah sepenuhnya terkirim — tidak perlu di-reminder
        if (isDisplayedFullyShipped(item)) return;
        
        const hpos = getHpoEntries(item);
        const siemensHpos = hpos
            .filter(hpo => hpo.vendorName && hpo.vendorName.toLowerCase().includes('siemens'))
            .sort((a, b) => {
                const typeA = getHpoReferenceType(a, soDetail.value?.number || '')
                const typeB = getHpoReferenceType(b, soDetail.value?.number || '')
                if (typeA === 'THIS_HSO' && typeB !== 'THIS_HSO') return -1
                if (typeA !== 'THIS_HSO' && typeB === 'THIS_HSO') return 1
                return 0
            });
        
        let remainingToPush = item.qty_to_order;
        if (siemensHpos.length > 0) {
            siemensHpos.forEach(hpo => {
                const shipment = getHpoShipment(item, hpo.poNumber);
                const status = getVisualStatus(shipment);
                if (['Follow up with our forwarder', 'ETA Port JKT', 'Already in siemens Warehouse'].includes(status)) {
                    const pushQty = Math.min(hpo.quantity || 0, remainingToPush);
                    if (pushQty > 0) {
                        reminderItems.push({
                            hpoNumber: hpo.poNumber,
                            itemCode: item.code,
                            itemName: item.name,
                            qty: pushQty,
                            hpoFullQty: hpo.quantity,
                            status: status === 'Follow up with our forwarder' ? 'Ex-Works' : status === 'ETA Port JKT' ? 'ETA JKT' : 'Tiba Dunex',
                            exworkDate: shipment.exwork_waiting ? 'Waiting for confirmation' : (shipment.exwork_date || '-'),
                            etaDate: shipment.eta_date || '-',
                            dunexDate: shipment.dunex_date || '-',
                            note: shipment.admin_notes || '-'
                        });
                        remainingToPush -= pushQty;
                    }
                }
            });
        }
    });

    if (reminderItems.length === 0) {
        alert("Tidak ada item yang berstatus Ex-Works, ETA JKT, atau Tiba Dunex untuk HSO ini.");
        return;
    }

    const hsoNumber = soDetail.value?.number || '-';
    const customerName = soDetail.value?.client || '-';

    const dataToExport = reminderItems.map(item => ({
        "No HSO": hsoNumber,
        "Nama Customer": customerName,
        "No HPO (Purchase Order)": item.hpoNumber,
        "Kode Barang (MLFB)": item.itemCode,
        "Nama Barang": item.itemName,
        "Qty (Kebutuhan Order)": item.qty,
        "Qty HPO Keseluruhan": item.hpoFullQty,
        "Status Logistik": item.status,
        "Tanggal Ex-Works": item.exworkDate,
        "Tanggal ETA JKT": item.etaDate,
        "Tanggal Tiba Dunex": item.dunexDate,
        "Catatan": item.note
    }));

    const ws = XLSX.utils.json_to_sheet(dataToExport);

    // Auto-size columns
    const colWidths = [
        { wch: 15 }, // No HSO
        { wch: 30 }, // Nama Customer
        { wch: 22 }, // No HPO
        { wch: 22 }, // Kode Barang
        { wch: 45 }, // Nama Barang
        { wch: 20 }, // Qty (Kebutuhan Order)
        { wch: 20 }, // Qty HPO Keseluruhan
        { wch: 18 }, // Status Logistik
        { wch: 18 }, // Tanggal Ex-Works
        { wch: 18 }, // Tanggal ETA JKT
        { wch: 18 }, // Tanggal Tiba Dunex
        { wch: 35 }  // Catatan
    ];
    ws['!cols'] = colWidths;

    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Reminder PO");

    const safeSoNumber = (soDetail.value.number || 'SO').replace(/[\/\\]/g, '_');
    XLSX.writeFile(wb, `REMINDER_PO_${safeSoNumber}.xlsx`);
}

const exportAllHpoExcel = () => {
    if (!soDetail.value || !soDetail.value.items) return;
    
    const hpoItems = [];
    
    soDetail.value.items.forEach(item => {
        const hpos = getHpoEntries(item);
        if (hpos.length > 0) {
            hpos.forEach(hpo => {
                const shipment = getHpoShipment(item, hpo.poNumber);
                const status = getVisualStatus(shipment);
                hpoItems.push({
                    hpoNumber: hpo.poNumber,
                    itemCode: item.code,
                    itemName: item.name,
                    qtyOrder: item.qty_order,
                    qtyHpo: hpo.quantity || item.qty_order,
                    status: status === 'Follow up with our forwarder' ? 'Ex-Works' : status === 'ETA Port JKT' ? 'ETA JKT' : status === 'Already in siemens Warehouse' ? 'Tiba Dunex' : status === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo' : status,
                    exworkDate: shipment.exwork_waiting ? 'Waiting for confirmation' : (shipment.exwork_date || '-'),
                    etaDate: shipment.eta_date || '-',
                    dunexDate: shipment.dunex_date || '-',
                    hokiindoDate: shipment.hokiindo_date || '-',
                    note: shipment.admin_notes || item.logistics_note || '-'
                });
            });
        } else if (item.logistics_hpo && item.logistics_hpo.trim().length > 0) {
            // Fallback for HPO from DB/Excel manual input when getHpoEntries is empty
            const status = item.logistics_status || 'Follow up with our forwarder';
            hpoItems.push({
                hpoNumber: item.logistics_hpo,
                itemCode: item.code,
                itemName: item.name,
                qtyOrder: item.qty_order,
                qtyHpo: item.qty_order,
                status: status === 'Follow up with our forwarder' ? 'Ex-Works' : status === 'ETA Port JKT' ? 'ETA JKT' : status === 'Already in siemens Warehouse' ? 'Tiba Dunex' : status === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo' : status,
                exworkDate: item.exwork_waiting ? 'Waiting for confirmation' : (item.exwork_date || '-'),
                etaDate: item.eta_date || '-',
                dunexDate: item.dunex_date || '-',
                hokiindoDate: item.hokiindo_date || '-',
                note: item.logistics_note || '-'
            });
        }
    });

    if (hpoItems.length === 0) {
        alert("Tidak ada item yang memiliki nomor HPO untuk HSO ini.");
        return;
    }

    const hsoNumber = soDetail.value?.number || '-';
    const customerName = soDetail.value?.client || '-';

    const dataToExport = hpoItems.map(item => ({
        "No HSO": hsoNumber,
        "Nama Customer": customerName,
        "No HPO (Purchase Order)": item.hpoNumber,
        "Kode Barang (MLFB)": item.itemCode,
        "Nama Barang": item.itemName,
        "Qty Order (SO)": item.qtyOrder,
        "Qty HPO": item.qtyHpo,
        "Status Logistik": item.status,
        "Tanggal Ex-Works": item.exworkDate,
        "Tanggal ETA JKT": item.etaDate,
        "Tanggal Tiba Dunex": item.dunexDate,
        "Tanggal Tiba Hokiindo": item.hokiindoDate,
        "Catatan": item.note
    }));

    const ws = XLSX.utils.json_to_sheet(dataToExport);

    // Auto-size columns
    const colWidths = [
        { wch: 15 }, // No HSO
        { wch: 30 }, // Nama Customer
        { wch: 22 }, // No HPO
        { wch: 22 }, // Kode Barang
        { wch: 45 }, // Nama Barang
        { wch: 12 }, // Qty Order
        { wch: 10 }, // Qty HPO
        { wch: 18 }, // Status Logistik
        { wch: 18 }, // Tanggal Ex-Works
        { wch: 18 }, // Tanggal ETA JKT
        { wch: 18 }, // Tanggal Tiba Dunex
        { wch: 18 }, // Tanggal Tiba Hokiindo
        { wch: 35 }  // Catatan
    ];
    ws['!cols'] = colWidths;

    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Semua HPO");

    const safeSoNumber = (soDetail.value.number || 'SO').replace(/[\/\\]/g, '_');
    XLSX.writeFile(wb, `ALL_HPO_${safeSoNumber}.xlsx`);
}

// --- EXPORT FULL HSO EXCEL (SEMUA DATA) ---
const exportFullHsoExcel = () => {
    if (!soDetail.value) return;

    const hsoNumber = soDetail.value.number || '-';
    const customerName = soDetail.value.client || '-';
    const safeSoNumber = hsoNumber.replace(/[\/\\]/g, '_');

    // ======== SHEET 1: INFO HEADER HSO ========
    const headerData = [
        { "Field": "No HSO",           "Value": hsoNumber },
        { "Field": "Nama Customer",    "Value": customerName },
        { "Field": "No PO Customer",   "Value": soDetail.value.po_number || '-' },
        { "Field": "Tanggal SO",       "Value": formatDateSimple(soDetail.value.date) || '-' },
        { "Field": "Status",          "Value": soDetail.value.status_global || '-' },
        { "Field": "Alamat Pengiriman","Value": soDetail.value.to_address || '-' },
        { "Field": "Catatan SO",       "Value": soDetail.value.notes || '-' },
        { "Field": "Sub Total",        "Value": soDetail.value.sub_total || 0 },
        { "Field": "Pajak",           "Value": soDetail.value.tax_amount || 0 },
        { "Field": "Total Amount",     "Value": soDetail.value.total_amount || 0 },
        { "Field": "Total Item",       "Value": soDetail.value.items?.length || 0 },
    ];

    const wsHeader = XLSX.utils.json_to_sheet(headerData);
    wsHeader['!cols'] = [{ wch: 22 }, { wch: 50 }];

    // ======== SHEET 2: SEMUA ITEM + LOGISTIK ========
    const itemsData = (soDetail.value.items || []).map((item, idx) => {
        const hpoEntries = getHpoEntries(item);
        const hpoNumbers = hpoEntries.map(h => h.poNumber).join(', ') || item.logistics_hpo || '-';
        const hpoVendors = hpoEntries.map(h => h.vendorName || '-').join(', ') || '-';
        const hpoQtys  = hpoEntries.map(h => h.quantity).join(', ') || '-';

        const visualStatus = getVisualStatus({ 
            current_status: item.logistics_status,
            exwork_date: item.exwork_date,
            exwork_waiting: item.exwork_waiting,
            eta_date: item.eta_date,
            dunex_date: item.dunex_date,
            hokiindo_date: item.hokiindo_date
        });

        const statusLabel = visualStatus === 'Follow up with our forwarder' ? 'Ex-Works'
            : visualStatus === 'ETA Port JKT' ? 'ETA Port JKT'
            : visualStatus === 'Already in siemens Warehouse' ? 'Tiba Dunex'
            : visualStatus === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo'
            : visualStatus === 'Hold by Customer' ? 'Hold by Customer'
            : visualStatus || 'Pending Process';

        return {
            "No": idx + 1,
            "Kode Produk (MLFB)": item.code || '-',
            "Nama Produk": item.name || '-',
            "Satuan": item.unit || '-',
            "Qty Order (SO)": item.qty_order || 0,
            "Qty Sudah Dikirim (DO)": item.qty_shipped || 0,
            "Qty Sisa": item.qty_remaining || 0,
            "Stock Gudang": item.parsed_stock_qty || 0,
            "Qty Perlu Dipesan": item.qty_to_order || 0,
            "Status Logistik": statusLabel,
            "No HPO (Purchase Order)": hpoNumbers,
            "Vendor HPO": hpoVendors,
            "Qty HPO": hpoQtys,
            "Tgl Ex-Works": item.exwork_waiting ? 'Waiting for confirmation' : (formatDateSimple(item.exwork_date) || '-'),
            "Tgl ETA Port JKT": formatDateSimple(item.eta_date) || '-',
            "Tgl Tiba Dunex": formatDateSimple(item.dunex_date) || '-',
            "Tgl Tiba Hokiindo": formatDateSimple(item.hokiindo_date) || '-',
            "Catatan Admin": item.admin_note || '-',
            "Catatan Logistik": item.logistics_note || '-',
        };
    });

    const wsItems = XLSX.utils.json_to_sheet(itemsData);
    wsItems['!cols'] = [
        { wch: 5  }, // No
        { wch: 22 }, // Kode Produk
        { wch: 48 }, // Nama Produk
        { wch: 8  }, // Satuan
        { wch: 12 }, // Qty Order
        { wch: 18 }, // Qty Sudah Dikirim
        { wch: 10 }, // Qty Sisa
        { wch: 12 }, // Stock
        { wch: 16 }, // Qty Perlu Dipesan
        { wch: 18 }, // Status Logistik
        { wch: 25 }, // No HPO
        { wch: 22 }, // Vendor HPO
        { wch: 10 }, // Qty HPO
        { wch: 20 }, // Tgl Ex-Works
        { wch: 18 }, // Tgl ETA Port
        { wch: 16 }, // Tgl Tiba Dunex
        { wch: 18 }, // Tgl Tiba Hokiindo
        { wch: 40 }, // Catatan Admin
        { wch: 40 }, // Catatan Logistik
    ];

    // ======== SHEET 3: DOKUMEN (DO & INVOICE) ========
    const doData = (soDetail.value.shipments || []).map(s => ({
        "Tipe Dokumen": "Delivery Order (DO)",
        "No Dokumen": s.no || '-',
        "Tanggal": formatDateSimple(s.date) || '-',
        "Status": s.status || '-',
    }));
    const invData = (soDetail.value.invoices || []).map(s => ({
        "Tipe Dokumen": "Invoice (SI)",
        "No Dokumen": s.no || '-',
        "Tanggal": formatDateSimple(s.date) || '-',
        "Status": s.status || '-',
    }));
    const wsDocs = XLSX.utils.json_to_sheet([...doData, ...invData]);
    wsDocs['!cols'] = [{ wch: 22 }, { wch: 22 }, { wch: 14 }, { wch: 16 }];

    // ======== BUILD WORKBOOK ========
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, wsHeader, "Info HSO");
    XLSX.utils.book_append_sheet(wb, wsItems, "Semua Item & Logistik");
    if (doData.length > 0 || invData.length > 0) {
        XLSX.utils.book_append_sheet(wb, wsDocs, "Dokumen DO & Invoice");
    }

    XLSX.writeFile(wb, `HSO_DETAIL_${safeSoNumber}.xlsx`);
};

// Helper: Detect draft, unapproved, rejected, or closed POs
const isInvalidPo = (poNumberOrObj, statusName) => {
  let num = ''
  let st = ''
  if (typeof poNumberOrObj === 'object' && poNumberOrObj !== null) {
    num = (poNumberOrObj.number || poNumberOrObj.poNumber || poNumberOrObj.hpo_number || '').trim().toUpperCase()
    st = (poNumberOrObj.status_name || poNumberOrObj.poStatus || poNumberOrObj.statusName || statusName || '').trim().toLowerCase()
  } else {
    num = (poNumberOrObj || '').trim().toUpperCase()
    st = (statusName || '').trim().toLowerCase()
  }
  if (!num) return true
  if (num.startsWith('DFT.') || num.includes('DFT.') || num.startsWith('DRAFT') || num.includes('[DRAFT]')) return true
  if (['ditutup', 'ditolak', 'draf', 'draft', 'diajukan', 'unapproved', 'rejected', 'closed'].includes(st)) return true
  return false
}

// Helper: Check if a shipment has been unlinked by user
const isUnlinkedShipment = (s) => {
  if (!s) return false
  return s.current_status === 'UNLINKED' || String(s.admin_notes || '').includes('[UNLINKED]')
}

const getUnlinkedKey = (itemCode, hpoNumber) => {
  if (!itemCode || !hpoNumber) return ''
  return `${String(itemCode).trim().toUpperCase()}__${String(hpoNumber).trim().toUpperCase()}`
}

const isItemHpoUnlinked = (itemCode, hpoNumber) => {
  const targetKey = getUnlinkedKey(itemCode, hpoNumber)
  if (!targetKey) return false
  return (shipmentList.value || []).some(s => isUnlinkedShipment(s) && getUnlinkedKey(s.item_code, s.hpo_number) === targetKey)
}

// --- BACKGROUND HPO FETCH ---
const fetchHpoInBackground = async (soNumber) => {
  try {
    isSyncing.value = true
    isHpoSyncing.value = true
    syncMessage.value = 'Memuat status PO...'
    syncProgress.value = 30
    console.log(`Background: Fetching HPO for ${soNumber}...`)
    
    // Query Supabase database using paginated search
    syncProgress.value = 50
    let dbItems = []
    let page = 0
    const pageSize = 1000
    let hasMore = true
    let poError = null

    // 1. Build comprehensive search variants for HSO Number
    const searchVariants = new Set([soNumber])
    const parts = soNumber.split(/[\/\-]/)
    if (parts.length === 4) {
      searchVariants.add(`${parts[0]}/${parts[1]}/${parts[2]}/${parts[3]}`)
      searchVariants.add(`${parts[0]}/${parts[1]}/${parts[2]}/${parts[3].padStart(4, '0')}`)
      searchVariants.add(`${parts[0]}/${parts[1]}/${parts[2]}/${Number(parts[3])}`)
      searchVariants.add(`${parts[0]}-${parts[1]}-${parts[2]}-${parts[3]}`)
      searchVariants.add(`${parts[0]}-${parts[1]}-${parts[2]}-${parts[3].padStart(4, '0')}`)
      searchVariants.add(`${parts[1]}/${parts[2]}/${parts[3]}`)
      searchVariants.add(`${parts[1]}/${parts[2]}/${parts[3].padStart(4, '0')}`)
    }

    const orClauses = []
    searchVariants.forEach(variant => {
      orClauses.push(`detail_notes.ilike.%${variant}%`)
      orClauses.push(`hso_number.ilike.%${variant}%`)
    })
    const orFilter = orClauses.join(',')

    while (hasMore) {
      const { data, error } = await supabase
        .from('accurate_purchase_order_items')
        .select(`
          *,
          header:accurate_purchase_orders(
            id, number, trans_date, status_name, vendor_name
          )
        `)
        .or(orFilter)
        .range(page * pageSize, (page + 1) * pageSize - 1)
        .order('created_at', { ascending: false })
        .order('id', { ascending: false })

      if (error) {
        poError = error
        break
      }

      if (data && data.length > 0) {
        dbItems = dbItems.concat(data)
        if (data.length < pageSize) {
          hasMore = false
        } else {
          page++
        }
      } else {
        hasMore = false
      }
    }


    // NOTE: Step 2 (fetching extra HPO items via shipments.hpo_number) was removed intentionally.
    // Reason: If a user clears the Keterangan/detail_notes on an HPO item in Accurate,
    // that item should no longer be linked to this SO. Fetching by shipment.hpo_number caused
    // a circular recreation: delete shipment → still in DB → re-fetch → re-create shipment.
    // Items are ONLY sourced from Step 1 (query by HSO number in detail_notes / hso_number).


    // Fetch fresh shipment list from DB first so isItemHpoUnlinked is accurate
    const { data: initShips } = await supabase.from('shipments').select('*').eq('so_id', String(resolvedSoId.value || soDetail.value?.id))
    if (initShips) {
      shipmentList.value = initShips
    }

    const poData = { d: null }
    if (!poError && dbItems.length > 0) {
      poData.d = dbItems
        .filter(item => {
          if (isInvalidPo(item.header?.number, item.header?.status_name)) return false
          if (isItemHpoUnlinked(item.item_code, item.header?.number)) return false
          return true
        })
        .map(item => ({
          poId: item.header?.id,
          poNumber: item.header?.number,
          poDate: item.header?.trans_date,
          poStatus: item.header?.status_name || 'Open',
          itemCode: item.item_code,
          itemName: item.item_name,
          quantity: item.quantity,
          description: item.detail_notes,
          hsoNumber: item.hso_number,
          vendorName: item.header?.vendor_name
        }))
    }
    
    syncProgress.value = 60
    
    const mapping = {}
    const items = poData?.d || []
    const totalItems = items.length
    
    items.forEach((item, idx) => {
      if (item.itemCode && item.poNumber && !isInvalidPo(item.poNumber, item.poStatus) && !isItemHpoUnlinked(item.itemCode, item.poNumber)) {
        if (mapping[item.itemCode] && !mapping[item.itemCode].includes(item.poNumber)) {
          mapping[item.itemCode] += `, ${item.poNumber}`
        } else if (!mapping[item.itemCode]) {
          mapping[item.itemCode] = item.poNumber
        }
      }
      syncProgress.value = 60 + Math.round((idx + 1) / Math.max(totalItems, 1) * 35)
    })
    
    hpoMapping.value = mapping
    hpoDetails.value = items
    console.log(`Background: Found ${Object.keys(mapping).length} HPO mappings, ${items.length} active PO items`)

    // Fetch all sibling items from the same POs for Smart FIFO Waterfall Allocation
    const uniquePoIds = Array.from(new Set(items.map(i => i.poId).filter(Boolean)))
    if (uniquePoIds.length > 0) {
      try {
        const { data: sibData } = await supabase
          .from('accurate_purchase_order_items')
          .select('id, po_id, item_code, item_name, quantity, detail_notes, hso_number, created_at, header:accurate_purchase_orders(id, number, trans_date)')
          .in('po_id', uniquePoIds)
        if (sibData) {
          allSiblingPoItems.value = sibData.map(p => ({
            id: p.id,
            poId: p.po_id,
            poNumber: p.header?.number,
            poDate: p.header?.trans_date,
            itemCode: p.item_code,
            itemName: p.item_name,
            quantity: p.quantity,
            description: p.detail_notes,
            hsoNumber: p.hso_number,
            createdAt: p.created_at
          }))
        }
      } catch (sibErr) {
        console.warn('Error loading sibling PO items in background:', sibErr)
      }
    }

    if (soDetail.value && soDetail.value.items) {
        // Fetch fresh shipment list from DB to ensure local state is 100% up to date with any recent saves
        const { data: freshShips } = await supabase.from('shipments').select('*').eq('so_id', String(resolvedSoId.value || soDetail.value.id))
        if (freshShips) {
          shipmentList.value = freshShips
        }

        const missingShipments = []
        soDetail.value.items.forEach(item => {
          const hasHpo = mapping[item.code]
          if (hasHpo) {
            const hpos = hasHpo.split(',').map(x => x.trim()).filter(h => h && !isInvalidPo(h))
            hpos.forEach(hpo => {
              if (isItemHpoUnlinked(item.code, hpo)) return // Do not re-create unlinked shipments
              // Only create if no shipment exists for this specific (item_code, hpo_number) pair
              const hasShipment = shipmentList.value.some(s => s.item_code === item.code && s.hpo_number === hpo)
              if (!hasShipment) {
                missingShipments.push({
                  so_id: String(soDetail.value.id),
                  item_code: item.code,
                  hpo_number: hpo,
                  current_status: 'Follow up with our forwarder',
                  status_date: new Date().toISOString().split('T')[0],
                  shipment_type: 'IMPORT_PO'
                })
              }
            })
          }
        })
        
        if (missingShipments.length > 0) {
          console.log(`Healing: Creating ${missingShipments.length} missing shipment records...`)
          const { data: newShips, error: insertErr } = await supabase
            .from('shipments')
            .insert(missingShipments)
            .select()
            
          if (!insertErr && newShips) {
            shipmentList.value = [...shipmentList.value, ...newShips]
            console.log('Successfully healed missing shipments')
          } else if (insertErr) {
            console.warn('Healing error:', insertErr)
          }
        }

        // Re-sync items with cleaned shipmentList (ignoring invalid & unlinked)
        const cleanShipments = shipmentList.value.filter(s => {
          if (isUnlinkedShipment(s)) return false
          if (s.hpo_number && isInvalidPo(s.hpo_number)) return false
          return true
        })
        soDetail.value.items.forEach(item => {
          const myShipments = cleanShipments.filter(s => s.item_code === item.code && (s.item_seq === item.seq || s.item_seq == null))
          const sortedMyShipments = [...myShipments].sort((a, b) => {
            const aHasHpo = a.hpo_number ? 1 : 0
            const bHasHpo = b.hpo_number ? 1 : 0
            if (aHasHpo !== bHasHpo) return bHasHpo - aHasHpo
            const aTime = a.updated_at ? new Date(a.updated_at).getTime() : 0
            const bTime = b.updated_at ? new Date(b.updated_at).getTime() : 0
            return bTime - aTime
          })
          const myShipment = sortedMyShipments[0] || {}
          const shipmentWithNote = [...myShipments]
            .filter(s => !isUnlinkedShipment(s) && s.admin_notes && !s.admin_notes.includes('Auto-synced') && !s.admin_notes.includes('Auto-created'))
            .sort((a, b) => new Date(b.updated_at || b.created_at || 0) - new Date(a.updated_at || a.created_at || 0))[0]

          item.shipments_data = myShipments
          item.logistics_status = myShipment.current_status || 'Pending Process'
          item.logistics_hpo = (myShipment.hpo_number && !isInvalidPo(myShipment.hpo_number)) ? myShipment.hpo_number : null
          item.logistics_date = myShipment.status_date || myShipment.updated_at || null
          item.logistics_id = myShipment.id || null
          item.logistics_note = shipmentWithNote?.admin_notes || myShipment.admin_notes || item.logistics_note || null
          item.exwork_date = myShipment.exwork_date || null
          item.eta_date = myShipment.eta_date || null
          item.dunex_date = myShipment.dunex_date || null
          item.hokiindo_date = myShipment.hokiindo_date || null
          item.ready_date = myShipment.ready_date || null
        })
      }
      
      syncProgress.value = 100
  } catch (err) {
    console.warn('HPO fetch error:', err)
  } finally {
    isHpoSyncing.value = false
    isSyncing.value = false
    syncProgress.value = 0
  }
}

// --- BACKGROUND HDO FETCH ---
const fetchHdoInBackground = async (doNumbers) => {
  if (!doNumbers || doNumbers.length === 0) return

  try {
    isSyncing.value = true // Reuse sync indicator
    isHdoSyncing.value = true
    syncMessage.value = 'Sinkronisasi No. Resi dari Accurate...'
    syncProgress.value = 0 // Reset for HDO phase
    console.log(`Background: Fetching HDO Details for ${doNumbers.join(', ')}...`)
    
    // Phase 1: Request
    syncProgress.value = 30
    
    const { data: doData, error: doError } = await supabase.functions.invoke('accurate-sync-hdo', {
      body: { doNumbers }
    })
    
    if (!doError && doData?.d) {
      const mapping = {}
      const items = doData.d
      
      // Phase 2: Processing
      syncProgress.value = 70
      
      const newMapping = {}
      items.forEach(mapItem => {
        // mapItem structure: { itemCode, doNumber, doDate, note }
        const noteType = getNoteType(mapItem.note)
        const key = `${mapItem.itemCode}_${noteType}`
        newMapping[key] = mapItem.doNumber
      })
      
      hdoMapping.value = { ...hdoMapping.value, ...newMapping }
      console.log(`Background: Found ${Object.keys(newMapping).length} HDO mappings`)

      // Phase 3: Merge DO details into shipments
      if (doData.doDetails && Array.isArray(doData.doDetails)) {
        console.log('DO Details received:', doData.doDetails)
        // Update soDetail.shipments with item details from Accurate
        if (soDetail.value && soDetail.value.shipments) {
          const updatedShipments = soDetail.value.shipments.map(shipment => {
            const doDetail = doData.doDetails.find(d => d.number === shipment.no)
            if (doDetail) {
              console.log(`Merging items for ${shipment.no}:`, doDetail.items)
              return {
                ...shipment,
                items: doDetail.items,
                date: shipment.date || doDetail.date,
                source: 'ACCURATE' // Mark as from Accurate
              }
            }
            return shipment
          })
          
          // Force reactivity update
          soDetail.value = {
            ...soDetail.value,
            shipments: updatedShipments
          }
          
          console.log('Updated shipments:', soDetail.value.shipments)
        }
      }
    }

    syncProgress.value = 100

  } catch (err) {
    console.warn('HDO fetch error:', err)
  } finally {
    isHdoSyncing.value = false
    isSyncing.value = false
    syncProgress.value = 0
  }
}

// --- BACKGROUND HRI FETCH (Penerimaan Barang yang membawa keterangan HSO ini) ---
const fetchHriInBackground = async (soNumber) => {
  if (!soNumber) return
  try {
    const searchVariants = new Set([soNumber])
    const parts = soNumber.split(/[\/\-]/)
    if (parts.length === 4) {
      searchVariants.add(`${parts[0]}/${parts[1]}/${parts[2]}/${parts[3]}`)
      searchVariants.add(`${parts[0]}/${parts[1]}/${parts[2]}/${parts[3].padStart(4, '0')}`)
      searchVariants.add(`${parts[0]}/${parts[1]}/${parts[2]}/${Number(parts[3])}`)
      searchVariants.add(`${parts[0]}-${parts[1]}-${parts[2]}-${parts[3]}`)
      searchVariants.add(`${parts[0]}-${parts[1]}-${parts[2]}-${parts[3].padStart(4, '0')}`)
      searchVariants.add(`${parts[1]}/${parts[2]}/${parts[3]}`)
      searchVariants.add(`${parts[1]}/${parts[2]}/${parts[3].padStart(4, '0')}`)
    }

    const orClauses = []
    searchVariants.forEach(variant => {
      orClauses.push(`detail_notes.ilike.%${variant}%`)
      orClauses.push(`hso_number.ilike.%${variant}%`)
    })
    const orFilter = orClauses.join(',')

    const { data, error } = await supabase
      .from('accurate_receive_item_items')
      .select(`
        id, receive_item_id, item_code, item_name, quantity, unit_name, detail_notes, hso_number,
        ri:accurate_receive_items(id, number, vendor_name, trans_date, status_name, po_number)
      `)
      .or(orFilter)
      .order('created_at', { ascending: false })

    if (!error && data) {
      receiveItemDetails.value = data
      console.log(`[HRI] Loaded ${data.length} receive item(s) carrying HSO ${soNumber}`)
    }
  } catch (err) {
    console.warn('Error loading receive items for HSO:', err)
  }
}

// --- DATABASE LOGISTICS STATUS SYNC LOGIC ---
const isExcelParsing = ref(false)
const isExcelModalOpen = ref(false)
const excelRowsToUpdate = ref([]) // Matched items to update
const excelProgressCount = ref(0)
const detectedExcelCols = ref({ exwork: false, eta: false, delivery: false, status: false })


const syncFromLogisticsDb = async () => {
  if (!soDetail.value || !soDetail.value.items || soDetail.value.items.length === 0) return
  
  isExcelParsing.value = true
  try {
    const itemCodes = (soDetail.value.items || []).map(i => i.code).filter(Boolean)
    
    // Fetch matching tracking rows from Supabase (chunked to avoid URL length limit)
    const chunks = []
    for (let i = 0; i < itemCodes.length; i += 25) {
      chunks.push(itemCodes.slice(i, i + 25))
    }

    const queryResults = await Promise.all(chunks.map(chunk => 
      supabase
        .from('raw_forwarder_tracking')
        .select('*')
        .in('item_code', chunk)
    ))

    const rows = queryResults.flatMap(r => r.data || [])
    if (rows) forwarderTrackingList.value = rows
    
    if (!rows || rows.length === 0) {
      alert("Tidak ada data pelacakan di database yang cocok dengan item produk di SO ini. Pastikan Anda sudah mengunggah Excel logistik terbaru di Dashboard.")
      return
    }

    // Map database rows to mock rows structured like the old Excel parser
    const mockRows = rows.map(r => {
      let exworkVal = r.exwork_date || ''
      if (r.exwork_waiting) exworkVal = 'waiting'
      
      return {
        _hpo: r.hpo_number,
        _item: r.item_code,
        _exwork: exworkVal,
        _eta: r.eta_date || '',
        _delivery: r.delivery_date || '',
        _status: r.status || ''
      }
    })

    const hpoCol = '_hpo'
    const itemCol = '_item'
    const exworkCol = '_exwork'
    const etaCol = '_eta'
    const deliveryCol = '_delivery'
    const statusCol = '_status'

    detectedExcelCols.value = {
      exwork: true,
      eta: true,
      delivery: true,
      status: true
    }

    // Date parser helper
    const parseExcelDateLocal = (val) => {
      if (val === undefined || val === null || val === '') return null
      if (typeof val === 'string' && val.trim().toLowerCase().includes('waiting')) {
        return '__waiting__'
      }
      return val
    }

    // Extract date embedded in status text
    const extractDateFromText = (text) => {
      if (!text) return null
      const str = String(text).trim()
      
      const monthsMap = {
        jan: '01', feb: '02', mar: '03', apr: '04', may: '05', jun: '06',
        jul: '07', aug: '08', sep: '09', oct: '10', nov: '11', dec: '12',
        mei: '05', ags: '08', agu: '08', sep: '09', okt: '10', des: '12'
      }
      const textMatch = str.match(/(\d{1,2})[\s\-\/]*(jan|feb|mar|apr|may|jun|jul|aug|sep|oct|nov|dec|mei|ags|agu|okt|des)[a-z]*[\s\-\/]*(\d{2,4})/i)
      if (textMatch) {
        const d = textMatch[1].padStart(2, '0')
        const mKey = textMatch[2].toLowerCase()
        const m = monthsMap[mKey]
        let y = textMatch[3]
        if (y.length === 2) y = '20' + y
        return `${y}-${m}-${d}`
      }

      const dmy = str.match(/(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{2,4})/)
      if (dmy) {
        let y = dmy[3]
        if (y.length === 2) y = '20' + y
        const m = dmy[2].padStart(2, '0')
        const d = dmy[1].padStart(2, '0')
        return `${y}-${m}-${d}`
      }
      
      const ymd = str.match(/(\d{4})[\/\-](\d{1,2})[\/\-](\d{1,2})/)
      if (ymd) return `${ymd[1]}-${ymd[2].padStart(2, '0')}-${ymd[3].padStart(2, '0')}`
      
      return null
    }
    
    // Status mapper helper
    const mapStatusLocal = (excelStatus) => {
      if (!excelStatus) return 'Follow up with our forwarder'
      const s = String(excelStatus).trim().toLowerCase()
      if (s.includes('done delivery') || s.includes('delivered') || s.includes('billed') || s.includes('customer') || s.includes('hokiindo')) return 'Already in Hokiindo Raya'
      if (s.includes('siemens') || s.includes('dunex') || s.includes('warehouse') || s.includes('tiba gudang dunex') || s.includes('our warehouse') || s.includes('our wh')) return 'Already in siemens Warehouse'
      if (s.includes('transit') || s.includes('eta') || s.includes('port') || s.includes('jkt') || s.includes('jkt port')) return 'ETA Port JKT'
      if (s.includes('forwarder') || s.includes('ex-works') || s.includes('exwork') || s.includes('ready') || s.includes('factory') || s.includes('production') || s.includes('hold')) return 'Follow up with our forwarder'
      const exact = ['follow up with our forwarder', 'eta port jkt', 'already in siemens warehouse', 'already in hokiindo raya']
      const matched = exact.find(e => e.toLowerCase() === s)
      if (matched) return matched
      return 'Follow up with our forwarder'
    }
    
    // Match helpers for robust comparisons
    const cleanString = (val) => {
      if (!val) return ''
      return String(val).trim().toLowerCase().replace(/\s/g, '')
    }

    const isHpoMatch = (dbHpo, excelHpo) => {
      const normalize = (s) => String(s).trim().toLowerCase().replace(/[^a-z0-9]/g, '').replace(/0/g, 'o')
      const d = normalize(dbHpo)
      const e = normalize(excelHpo)
      if (!d || !e) return false
      if (d === e) return true
      if (d.includes(e) || e.includes(d)) return true
      return false
    }

    const isItemMatch = (dbItem, excelItem) => {
      if (!dbItem || !excelItem) return false
      const d = String(dbItem).trim().toLowerCase().replace(/[\s\-\.]/g, '')
      const e = String(excelItem).trim().toLowerCase().replace(/[\s\-\.]/g, '')
      if (!d || !e) return false
      return d === e || d.includes(e) || e.includes(d)
    }

    const getBestMatchingExcelRow = (matchingRows) => {
      if (!matchingRows || matchingRows.length === 0) return null
      if (matchingRows.length === 1) return matchingRows[0]
      
      const statusLevels = {
        'Already in Hokiindo Raya': 4,
        'Already in siemens Warehouse': 3,
        'ETA Port JKT': 2,
        'Follow up with our forwarder': 1,
        '': 0
      }
      
      return matchingRows.reduce((best, current) => {
        const bestStatus = statusCol ? mapStatusLocal(best[statusCol]) : ''
        const currentStatus = statusCol ? mapStatusLocal(current[statusCol]) : ''
        
        const bestLevel = statusLevels[bestStatus] || 0
        const currentLevel = statusLevels[currentStatus] || 0
        
        if (currentLevel !== bestLevel) {
          return currentLevel > bestLevel ? current : best
        }
        
        const bestDatesCount = (best[exworkCol] ? 1 : 0) + (best[etaCol] ? 1 : 0)
        const currentDatesCount = (current[exworkCol] ? 1 : 0) + (current[etaCol] ? 1 : 0)
        
        if (currentDatesCount !== bestDatesCount) {
          return currentDatesCount > bestDatesCount ? current : best
        }
        
        return best
      })
    }

    const matches = []
    const seenKeys = new Set()

    // ── PASS 1: DB Shipments yang sudah punya HPO ────────────────────────
    shipmentList.value.forEach(shipment => {
      if (!shipment.hpo_number || !shipment.item_code) return

      const soItemForShipment = soDetail.value?.items?.find(i => i.code === shipment.item_code)
      if (soItemForShipment && isDisplayedFullyShipped(soItemForShipment)) return

      const key = `${String(shipment.item_code).trim().toLowerCase()}||${String(shipment.hpo_number).trim().toLowerCase()}`
      if (seenKeys.has(key)) return

      const matchedExcelRows = mockRows.filter(row => {
        const excelHpo = row[hpoCol] ? String(row[hpoCol]).trim() : ''
        const excelItem = row[itemCol] ? String(row[itemCol]).trim() : ''
        return isItemMatch(shipment.item_code, excelItem) && isHpoMatch(shipment.hpo_number, excelHpo)
      })
      const matchingExcelRow = getBestMatchingExcelRow(matchedExcelRows)

      if (!matchingExcelRow) return

      seenKeys.add(key)

      let splitBreakdown = []
      if (matchedExcelRows.length > 1) {
        const groups = new Map()
        matchedExcelRows.forEach(r => {
          let rawSt = r[statusCol] ? mapStatusLocal(r[statusCol]) : 'Follow up with our forwarder'
          if (r[deliveryCol]) rawSt = 'Already in Hokiindo Raya'
          else if (r[etaCol]) rawSt = 'ETA Port JKT'
          else if (r[exworkCol]) rawSt = 'Follow up with our forwarder'

          const dispSt = rawSt === 'Follow up with our forwarder' ? 'Ex-Works'
            : rawSt === 'ETA Port JKT' ? 'ETA JKT'
            : rawSt === 'Already in siemens Warehouse' ? 'Tiba Dunex'
            : rawSt === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo'
            : rawSt

          let dispDt = '-'
          if (r[deliveryCol]) dispDt = formatDateSimple(parseExcelDateLocal(r[deliveryCol]))
          else if (r[etaCol]) dispDt = formatDateSimple(parseExcelDateLocal(r[etaCol]))
          else if (r[exworkCol]) dispDt = formatDateSimple(parseExcelDateLocal(r[exworkCol]))

          const gKey = `${dispSt}||${dispDt}`
          if (!groups.has(gKey)) {
            groups.set(gKey, { qty: 0, status: dispSt, date: dispDt })
          }
          groups.get(gKey).qty += (parseFloat(r._qty || 0) || 0)
        })
        splitBreakdown = Array.from(groups.values())
      }

      let excelExwork = exworkCol ? parseExcelDateLocal(matchingExcelRow[exworkCol]) : null
      let excelEta = etaCol ? parseExcelDateLocal(matchingExcelRow[etaCol]) : null
      let excelDelivery = deliveryCol ? parseExcelDateLocal(matchingExcelRow[deliveryCol]) : null
      let excelStatus = statusCol ? mapStatusLocal(matchingExcelRow[statusCol]) : ''
      const excelStatusText = statusCol ? String(matchingExcelRow[statusCol]) : ''

      if (excelStatusText) {
        if (!excelExwork && excelStatus === 'Follow up with our forwarder') {
          excelExwork = extractDateFromText(excelStatusText)
        }
        if (!excelEta && excelStatus === 'ETA Port JKT') {
          excelEta = extractDateFromText(excelStatusText)
        }
        if (!excelDelivery && (excelStatus === 'Already in siemens Warehouse' || excelStatus === 'Already in Hokiindo Raya')) {
          excelDelivery = extractDateFromText(excelStatusText)
        }
      }

      if (excelDelivery) {
        if (excelStatus !== 'Already in Hokiindo Raya' && excelStatus !== 'Already in siemens Warehouse') {
          excelStatus = 'Already in siemens Warehouse'
        }
      } else if (excelEta) {
        if (excelStatus === 'Follow up with our forwarder' || !excelStatus) {
          excelStatus = 'ETA Port JKT'
        }
      }

      const dbShipments = shipmentList.value.filter(s =>
        isItemMatch(s.item_code, shipment.item_code) && isHpoMatch(s.hpo_number, shipment.hpo_number)
      )
      const primaryShipment = dbShipments[0]

      if (!excelDelivery && (excelStatus === 'Already in siemens Warehouse' || excelStatus === 'Already in Hokiindo Raya')) {
        const dbAlreadyHasDelivery = primaryShipment && (primaryShipment.dunex_date || primaryShipment.hokiindo_date)
        if (!dbAlreadyHasDelivery) excelDelivery = getLocalDate()
      }

      matches.push({
        hpoNumber: shipment.hpo_number,
        itemCode: shipment.item_code,
        excelExwork,
        excelEta,
        excelDelivery,
        excelStatus,
        dbStatus: primaryShipment.current_status || '',
        dbExwork: primaryShipment.exwork_waiting ? 'Waiting for confirmation' : (primaryShipment.exwork_date || ''),
        dbEta: primaryShipment.eta_date || '',
        dbDelivery: primaryShipment.hokiindo_date || primaryShipment.dunex_date || '',
        shipmentIds: dbShipments.map(s => s.id),
        isVirtual: false,
        splitBreakdown
      })
    })

    // ── PASS 2: Items dengan hpoMapping yang belum ada di DB ─────────────
    if (soDetail.value && soDetail.value.items) {
      soDetail.value.items.forEach(item => {
        if (isDisplayedFullyShipped(item)) return
        const hpoVal = hpoMapping.value[item.code]
        if (!hpoVal) return

        const hpos = String(hpoVal).split(',').map(x => x.trim()).filter(Boolean)
        hpos.forEach(hpo => {
          const key = `${String(item.code).trim().toLowerCase()}||${hpo.trim().toLowerCase()}`
          
          const alreadySeen = Array.from(seenKeys).some(seenKey => {
            const [seenItem, seenHpo] = seenKey.split('||')
            return isItemMatch(item.code, seenItem) && isHpoMatch(hpo, seenHpo)
          })
          if (alreadySeen) return

          const matchedExcelRows = mockRows.filter(row => {
            const excelHpo = row[hpoCol] ? String(row[hpoCol]).trim() : ''
            const excelItem = row[itemCol] ? String(row[itemCol]).trim() : ''
            return isItemMatch(item.code, excelItem) && isHpoMatch(hpo, excelHpo)
          })
          const matchingExcelRow = getBestMatchingExcelRow(matchedExcelRows)

          if (!matchingExcelRow) return

          seenKeys.add(key)

          let splitBreakdown = []
          if (matchedExcelRows.length > 1) {
            const groups = new Map()
            matchedExcelRows.forEach(r => {
              let rawSt = r[statusCol] ? mapStatusLocal(r[statusCol]) : 'Follow up with our forwarder'
              if (r[deliveryCol]) rawSt = 'Already in Hokiindo Raya'
              else if (r[etaCol]) rawSt = 'ETA Port JKT'
              else if (r[exworkCol]) rawSt = 'Follow up with our forwarder'

              const dispSt = rawSt === 'Follow up with our forwarder' ? 'Ex-Works'
                : rawSt === 'ETA Port JKT' ? 'ETA JKT'
                : rawSt === 'Already in siemens Warehouse' ? 'Tiba Dunex'
                : rawSt === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo'
                : rawSt

              let dispDt = '-'
              if (r[deliveryCol]) dispDt = formatDateSimple(parseExcelDateLocal(r[deliveryCol]))
              else if (r[etaCol]) dispDt = formatDateSimple(parseExcelDateLocal(r[etaCol]))
              else if (r[exworkCol]) dispDt = formatDateSimple(parseExcelDateLocal(r[exworkCol]))

              const gKey = `${dispSt}||${dispDt}`
              if (!groups.has(gKey)) {
                groups.set(gKey, { qty: 0, status: dispSt, date: dispDt })
              }
              groups.get(gKey).qty += (parseFloat(r._qty || 0) || 0)
            })
            splitBreakdown = Array.from(groups.values())
          }

          let excelExwork = exworkCol ? parseExcelDateLocal(matchingExcelRow[exworkCol]) : null
          let excelEta = etaCol ? parseExcelDateLocal(matchingExcelRow[etaCol]) : null
          let excelDelivery = deliveryCol ? parseExcelDateLocal(matchingExcelRow[deliveryCol]) : null
          let excelStatus = statusCol ? mapStatusLocal(matchingExcelRow[statusCol]) : ''
          const excelStatusText = statusCol ? String(matchingExcelRow[statusCol]) : ''

          if (excelStatusText) {
            if (!excelExwork && excelStatus === 'Follow up with our forwarder') {
              excelExwork = extractDateFromText(excelStatusText)
            }
            if (!excelEta && excelStatus === 'ETA Port JKT') {
              excelEta = extractDateFromText(excelStatusText)
            }
            if (!excelDelivery && (excelStatus === 'Already in siemens Warehouse' || excelStatus === 'Already in Hokiindo Raya')) {
              excelDelivery = extractDateFromText(excelStatusText)
            }
          }

          if (excelDelivery) {
            if (excelStatus !== 'Already in Hokiindo Raya' && excelStatus !== 'Already in siemens Warehouse') {
              excelStatus = 'Already in siemens Warehouse'
            }
          } else if (excelEta) {
            if (excelStatus === 'Follow up with our forwarder' || !excelStatus) {
              excelStatus = 'ETA Port JKT'
            }
          }

          if (!excelDelivery && (excelStatus === 'Already in siemens Warehouse' || excelStatus === 'Already in Hokiindo Raya')) {
            excelDelivery = getLocalDate()
          }

          matches.push({
            hpoNumber: hpo,
            itemCode: item.code,
            excelExwork,
            excelEta,
            excelDelivery,
            excelStatus,
            dbStatus: '(Akan Dibuat)',
            dbExwork: '-',
            dbEta: '-',
            dbDelivery: '-',
            shipmentIds: [],
            isVirtual: true,
            splitBreakdown
          })
        })
      })
    }

    console.log('[ExcelSync] Total matches found:', matches.length)
    
    if (matches.length === 0) {
      alert("Tidak ada item SO dengan nomor HPO yang cocok dengan database pelacakan. Pastikan nomor HPO di PO Siemens sudah diinput dengan benar.")
      return
    }

    excelRowsToUpdate.value = matches
    isExcelModalOpen.value = true
  } catch (err) {
    console.error(err)
    alert("Gagal mensinkronkan status logistik dari database: " + err.message)
  } finally {
    isExcelParsing.value = false
  }
}

const applyExcelUpdates = async () => {
  isExcelParsing.value = true
  excelProgressCount.value = 0
  let successCount = 0
  let errorCount = 0
  
  for (const item of excelRowsToUpdate.value) {
    try {
      console.log(`[ApplyExcel] ${item.itemCode} | ${item.hpoNumber} | virtual=${item.isVirtual} | ids=${JSON.stringify(item.shipmentIds)} | status=${item.excelStatus} | exwork=${item.excelExwork}`)
      
      if (item.isVirtual) {
        // Create new shipment record in database
        const insertPayload = {
          so_id: String(soDetail.value.id),
          item_code: item.itemCode,
          hpo_number: item.hpoNumber,
          shipment_type: 'IMPORT_PO'
        }
        if (item.excelStatus) {
          insertPayload.current_status = item.excelStatus
          insertPayload.status_date = new Date().toISOString().split('T')[0]
        } else {
          insertPayload.current_status = 'Follow up with our forwarder'
          insertPayload.status_date = new Date().toISOString().split('T')[0]
        }
        if (item.excelExwork === '__waiting__') {
          insertPayload.exwork_waiting = true
          insertPayload.exwork_date = null
        } else if (item.excelExwork) insertPayload.exwork_date = item.excelExwork
        if (item.excelEta) insertPayload.eta_date = item.excelEta
        
        // Map excelDelivery based on status
        if (item.excelDelivery) {
          if (item.excelStatus === 'Already in Hokiindo Raya') {
            insertPayload.hokiindo_date = item.excelDelivery
            insertPayload.dunex_date = item.excelDelivery
          } else if (item.excelStatus === 'Already in siemens Warehouse') {
            insertPayload.dunex_date = item.excelDelivery
            insertPayload.hokiindo_date = null
          }
        }
        
        console.log(`[ApplyExcel] INSERT payload:`, insertPayload)
        const { error } = await supabase
          .from('shipments')
          .insert(insertPayload)
          
        if (error) throw error
        successCount++
        console.log(`[ApplyExcel] INSERT OK: ${item.itemCode}`)
      } else {
        // Update existing shipment record in database
        const updateData = {}
        if (item.hpoNumber) {
          updateData.hpo_number = item.hpoNumber
        }
        if (item.excelStatus) {
          updateData.current_status = item.excelStatus
          updateData.status_date = new Date().toISOString().split('T')[0]
          
          // Clear future dates if we go back to an earlier stage
          if (item.excelStatus === 'Follow up with our forwarder') {
            updateData.eta_date = item.excelEta || null
            updateData.dunex_date = null
            updateData.hokiindo_date = null
          } else if (item.excelStatus === 'ETA Port JKT') {
            updateData.dunex_date = null
            updateData.hokiindo_date = null
          } else if (item.excelStatus === 'Already in siemens Warehouse') {
            updateData.hokiindo_date = null
          }
        }
        
        // Sync Ex-Works date if column is defined
        if (detectedExcelCols.value.exwork) {
          if (item.excelExwork === '__waiting__') {
            updateData.exwork_waiting = true
            updateData.exwork_date = null
          } else {
            updateData.exwork_waiting = false
            updateData.exwork_date = item.excelExwork || null
          }
        }
        
        // Sync ETA date if column is defined
        if (detectedExcelCols.value.eta) {
          updateData.eta_date = item.excelEta || null
        }
        
        if (item.excelDelivery) {
          if (item.excelStatus === 'Already in Hokiindo Raya') {
            updateData.hokiindo_date = item.excelDelivery
            if (!item.dbDelivery || item.dbDelivery === '-') {
              updateData.dunex_date = item.excelDelivery
            }
          } else if (item.excelStatus === 'Already in siemens Warehouse') {
            updateData.dunex_date = item.excelDelivery
            updateData.hokiindo_date = null
          }
        }
        
        updateData.updated_at = new Date().toISOString()

        // Skip if no shipment IDs to update
        if (!item.shipmentIds || item.shipmentIds.length === 0) {
          console.warn(`[ApplyExcel] SKIP - no shipmentIds for ${item.itemCode} | ${item.hpoNumber}`)
          errorCount++
          continue
        }
        
        console.log(`[ApplyExcel] UPDATE ids=${item.shipmentIds} payload:`, updateData)
        const { error } = await supabase
          .from('shipments')
          .update(updateData)
          .in('id', item.shipmentIds)
          
        if (error) throw error
        successCount += item.shipmentIds.length
        console.log(`[ApplyExcel] UPDATE OK: ${item.itemCode} (${item.shipmentIds.length} records)`)
      }
    } catch (err) {
      console.error(`[ApplyExcel] ERROR for ${item.itemCode} | ${item.hpoNumber}:`, err)
      errorCount++
    } finally {
      excelProgressCount.value++
    }
  }
  
  isExcelParsing.value = false
  isExcelModalOpen.value = false
  
  alert(`Berhasil memproses pembaruan ${successCount} data pelacakan di database!`)
  
  // Reload SO detail and shipments to reflect changes
  fetchDetail()
}

const fetchLinkedHpb = async () => {
  if (!soDetail.value?.number) return
  try {
    const { data, error } = await supabase.functions.invoke('accurate-create-hpb', {
      body: { action: 'find-hpb-by-so', soNumber: soDetail.value.number }
    })
    if (!error && data?.s) {
      linkedHpbs.value = data.matches || []
      console.log('Linked HPBs loaded:', linkedHpbs.value)
    }
  } catch (err) {
    console.error('Failed to fetch linked HPBs:', err)
  }
}

const invokeEdgeFunctionWithRetry = async (functionName, options, maxRetries = 2) => {
  let attempt = 0
  while (attempt <= maxRetries) {
    try {
      const res = await supabase.functions.invoke(functionName, options)
      if (res.error && (res.error.name === 'FunctionsFetchError' || res.error.message?.includes('Failed to send')) && attempt < maxRetries) {
        attempt++
        await new Promise(r => setTimeout(r, 600 * attempt))
        continue
      }
      return res
    } catch (err) {
      if (attempt < maxRetries) {
        attempt++
        await new Promise(r => setTimeout(r, 600 * attempt))
        continue
      }
      throw err
    }
  }
}

// --- 2. DATA FETCHING ---
const fetchDetail = async (skipHpoSync = false, showLoader = true) => {
  errorMessage.value = null
  if (showLoader) {
    isLoading.value = true
    loadingProgress.value = 0
    loadingMessage.value = 'Menghubungkan ke Accurate...'
  }
  
  try {
    const activeRouteParam = decodeURIComponent(String(route.params.soNumber || routeId || '')).trim()
    
    // Pastikan resolvedSoId di-reset jika berpindah ke nomor SO yang berbeda
    if (soDetail.value?.number && normalizeHso(soDetail.value.number) !== normalizeHso(activeRouteParam)) {
      resolvedSoId.value = null
    }

    const isNumeric = /^\d+$/.test(activeRouteParam)
    let targetNumber = isNumeric ? '' : activeRouteParam.replace(/-/g, '/')
    let matchedSo = null
    let targetId = (typeof resolvedSoId.value === 'number' && resolvedSoId.value > 0) ? resolvedSoId.value : (isNumeric ? parseInt(activeRouteParam, 10) : null)

    // 1. Coba cari di local cache (hir_sales_orders_cache_v1)
    try {
      const rawCache = localStorage.getItem('hir_sales_orders_cache_v1')
      if (rawCache) {
        const cachedOrders = JSON.parse(rawCache)
        if (Array.isArray(cachedOrders) && cachedOrders.length > 0) {
          if (targetId) {
            matchedSo = cachedOrders.find(o => extractNumericId(o) === targetId)
          }
          if (!matchedSo && targetNumber) {
            matchedSo = cachedOrders.find(o => (o.no_so || o.number) === targetNumber || (o.no_so || o.number)?.toLowerCase() === targetNumber.toLowerCase()) ||
                        cachedOrders.find(o => normalizeHso(o.no_so || o.number) === normalizeHso(targetNumber))
            if (!matchedSo) {
              const targetParsed = parseOrderComponents(targetNumber)
              if (targetParsed) {
                matchedSo = cachedOrders.find(o => {
                  const p = parseOrderComponents(o.no_so || o.number)
                  return p && p.prefix === targetParsed.prefix && p.year === targetParsed.year && p.month === targetParsed.month && p.num === targetParsed.num
                }) || cachedOrders.find(o => {
                  const p = parseOrderComponents(o.no_so || o.number)
                  return p && p.year === targetParsed.year && p.month === targetParsed.month && p.num === targetParsed.num
                })
              }
            }
          }
        }
      }
    } catch (e) {
      console.warn('Gagal membaca cache lokal SO:', e)
    }

    if (!targetId && matchedSo) {
      targetId = extractNumericId(matchedSo)
    }

    // 2. Jika belum dapat targetId, query ke Accurate API via accurate-list-so
    if (!targetId && targetNumber) {
      loadingMessage.value = `Mencari ID untuk ${targetNumber}...`
      try {
        const { data: listData, error: listError } = await invokeEdgeFunctionWithRetry('accurate-list-so', {
          body: { 
            filterNumber: targetNumber,
            fields: 'id,number,transDate,customer,totalAmount,statusName,percentShipped,poNumber,description'
          }
        }, 0)
        
        if (listError) throw listError
        
        const found = listData?.d?.find(so => so.number === targetNumber) ||
                      listData?.d?.find(so => so.number?.toLowerCase() === targetNumber.toLowerCase()) ||
                      listData?.d?.find(so => normalizeHso(so.number) === normalizeHso(targetNumber))
        
        if (found) {
          targetId = extractNumericId(found)
          matchedSo = found
        }
      } catch (errList) {
        console.warn('Gagal lookup via accurate-list-so:', errList)
      }
    }

    // 3. Fallback: Jika Accurate mengembalikan kosong (karena perbedaan digit sequence 01 vs 0001 atau HSB vs HSO), coba kandidat format standar
    if (!targetId && targetNumber) {
      const candidates = generateOrderNumberCandidates(targetNumber)
      if (candidates.length > 1) {
        for (const cand of candidates) {
          if (cand === targetNumber) continue
          loadingMessage.value = `Mencoba format alternatif ${cand}...`
          try {
            const { data: candData } = await invokeEdgeFunctionWithRetry('accurate-list-so', {
              body: { 
                filterNumber: cand, 
                fields: 'id,number,transDate,customer,totalAmount,statusName,percentShipped,poNumber,description' 
              }
            }, 0)
            const found = candData?.d?.find(so => so.number === cand || normalizeHso(so.number) === normalizeHso(cand))
            if (found) {
              targetId = extractNumericId(found)
              matchedSo = found
              // Sinkronkan URL rute di browser agar sesuai dengan nomor resmi di Accurate
              if (matchedSo.number && router.currentRoute.value.params.soNumber !== matchedSo.number.replace(/\//g, '-')) {
                router.replace(`/sales-orders/${matchedSo.number.replace(/\//g, '-')}`)
              }
              break
            }
          } catch (errCand) {
            console.warn(`Pencarian format alternatif ${cand} gagal:`, errCand)
          }
        }
      }
    }

    if (!targetId) {
      throw new Error(`Sales Order dengan nomor "${targetNumber || activeRouteParam}" tidak ditemukan di Accurate Online. Pastikan nomor sudah tersimpan di Accurate.`)
    }
    resolvedSoId.value = targetId

    loadingProgress.value = 20
    loadingMessage.value = 'Mengambil data HSO...'
    
    let accData = null
    let accError = null

    console.log('[AccurateProxy] Fetching detail-so for ID:', targetId)
    try {
      // ✅ Pakai VPS proxy (hso-sync.hokiindo.co.id) — jauh lebih cepat dari Supabase Cloud
      const res = await getDetailSo(targetId, 'sales-order')
      accData = res?.data
      accError = res?.error
      console.log('[AccurateProxy] detail-so response:', accData?.s, '| error:', accError || 'none')
    } catch (errCall) {
      accError = errCall?.message || errCall
      console.error('[AccurateProxy] detail-so error:', errCall)
    }
    
    loadingProgress.value = 50

    let d = null
    if (accData && accData.s && accData.d) {
      d = accData.d
      isAccurateDegraded.value = false
    } else {
      console.warn('Accurate detail.do failed/timed out. Attempting graceful fallback:', accError || accData?.error || 'Invalid response')
      
      // Ensure we have matchedSo with full header info
      if (!matchedSo || (!matchedSo.customer && !matchedSo.client)) {
        try {
          const filterParam = targetNumber || (matchedSo?.number) || (matchedSo?.no_so) || String(targetId)
          const { data: listData } = await invokeEdgeFunctionWithRetry('accurate-list-so', {
            body: { 
              filterNumber: filterParam,
              fields: 'id,number,transDate,customer,totalAmount,statusName,percentShipped,poNumber,description'
            }
          }, 0)
          const found = listData?.d?.find(so => extractNumericId(so) === targetId || so.number === targetNumber || normalizeHso(so.number) === normalizeHso(targetNumber)) || listData?.d?.[0]
          if (found) {
            matchedSo = { ...(matchedSo || {}), ...found }
          }
        } catch (errListFallback) {
          console.warn('Fallback list fetch notice:', errListFallback)
        }
      }

      if (matchedSo) {
        isAccurateDegraded.value = true
        d = {
          id: extractNumericId(matchedSo) || targetId,
          number: matchedSo.number || matchedSo.no_so || targetNumber || `SO-${targetId}`,
          transDate: matchedSo.transDate || matchedSo.transDateView || matchedSo.tgl || matchedSo.date || '',
          customer: matchedSo.customer || { name: matchedSo.client || matchedSo.customer_name || 'Pelanggan' },
          poNumber: matchedSo.poNumber || matchedSo.po_number || '-',
          totalAmount: matchedSo.totalAmount || matchedSo.amount || matchedSo.total_amount || 0,
          statusName: matchedSo.statusName || matchedSo.status || matchedSo.status_name || 'Menunggu diproses',
          description: matchedSo.description || '',
          processHistory: [],
          detailItem: []
        }
      } else {
        throw new Error(accData?.error || accData?.message || accError?.message || "Gagal mengambil data dari Accurate (Response Invalid).")
      }
    }
    const history = d?.processHistory || []
    const rawItems = d?.detailItem || []
    const sortedItems = rawItems.sort((a, b) => (a.seq || 0) - (b.seq || 0))

    loadingProgress.value = 70
    loadingMessage.value = 'Memuat data pengiriman...'

    const { data: shipData } = await supabase.from('shipments').select('*').eq('so_id', String(resolvedSoId.value))
    let currentShips = shipData || []

    shipmentList.value = currentShips

    // Load accurate PO items already in Supabase for this SO
    try {
      const soNum = d.number || ''
      const searchVariants = [soNum, soNum.replace(/\//g, '-'), soNum.replace(/-/g, '/')]
      const orClauses = []
      searchVariants.filter(Boolean).forEach(v => {
        orClauses.push(`detail_notes.ilike.%${v}%`)
        orClauses.push(`hso_number.ilike.%${v}%`)
      })
      if (orClauses.length > 0) {
        const { data: poItemsData } = await supabase
          .from('accurate_purchase_order_items')
          .select('*, header:accurate_purchase_orders(id, number, trans_date, status_name, vendor_name)')
          .or(orClauses.join(','))

        if (poItemsData && poItemsData.length > 0) {
          hpoDetails.value = poItemsData
            .filter(item => !isInvalidPo(item.header?.number, item.header?.status_name) && !isItemHpoUnlinked(item.item_code, item.header?.number))
            .map(item => ({
              poId: item.header?.id,
              poNumber: item.header?.number,
              poDate: item.header?.trans_date,
              poStatus: item.header?.status_name || 'Open',
              itemCode: item.item_code,
              itemName: item.item_name,
              quantity: item.quantity,
              description: item.detail_notes,
              hsoNumber: item.hso_number,
              vendorName: item.header?.vendor_name,
              isFromAccurate: true
            }))

          // Fetch all sibling items from the same POs (for Smart FIFO Waterfall Allocation)
          const uniquePoIds = Array.from(new Set(poItemsData.map(i => i.header?.id || i.po_id).filter(Boolean)))
          if (uniquePoIds.length > 0) {
            supabase
              .from('accurate_purchase_order_items')
              .select('id, po_id, item_code, item_name, quantity, detail_notes, hso_number, created_at, header:accurate_purchase_orders(id, number, trans_date)')
              .in('po_id', uniquePoIds)
              .then(({ data: sibData }) => {
                if (sibData) {
                  allSiblingPoItems.value = sibData.map(p => ({
                    id: p.id,
                    poId: p.po_id,
                    poNumber: p.header?.number,
                    poDate: p.header?.trans_date,
                    itemCode: p.item_code,
                    itemName: p.item_name,
                    quantity: p.quantity,
                    description: p.detail_notes,
                    hsoNumber: p.hso_number,
                    createdAt: p.created_at
                  }))
                }
              })
              .catch(e => console.warn('Error loading sibling PO items in fetchDetail:', e))
          }
        }
      }
    } catch (poErr) {
      console.warn('Error loading accurate PO items from Supabase:', poErr)
    }

    // Load forwarder tracking sub-schedules & receive items (HRI) for items in this SO
    try {
      const itemCodes = sortedItems.map(i => i.item?.no || i.detailName || i.code).filter(Boolean)
      if (itemCodes.length > 0) {
        const chunks = []
        for (let i = 0; i < itemCodes.length; i += 25) {
          chunks.push(itemCodes.slice(i, i + 25))
        }

        const [trackResults, riResults] = await Promise.all([
          Promise.all(chunks.map(chunk => 
            supabase
              .from('raw_forwarder_tracking')
              .select('*')
              .in('item_code', chunk)
          )),
          Promise.all(chunks.map(chunk =>
            supabase
              .from('accurate_receive_item_items')
              .select(`
                id, receive_item_id, item_code, item_name, quantity, unit_name, detail_notes, hso_number,
                ri:accurate_receive_items(id, number, vendor_name, trans_date, status_name, po_number)
              `)
              .in('item_code', chunk)
          ))
        ])

        forwarderTrackingList.value = trackResults.flatMap(r => r.data || [])
        receiveItemDetails.value = riResults.flatMap(r => r.data || [])
      }
    } catch (trackErr) {
      console.warn('Error loading tracking & receive items from Supabase:', trackErr)
    }

    // Initialize hpoMapping directly from Supabase shipments & PO items
    const directMapping = {}
    ;(shipData || []).forEach(s => {
      if (s.item_code && s.hpo_number && !isInvalidPo(s.hpo_number) && !isUnlinkedShipment(s)) {
        if (directMapping[s.item_code] && !directMapping[s.item_code].includes(s.hpo_number)) {
          directMapping[s.item_code] += `, ${s.hpo_number}`
        } else if (!directMapping[s.item_code]) {
          directMapping[s.item_code] = s.hpo_number
        }
      }
    })
    ;(hpoDetails.value || []).forEach(p => {
      if (p.itemCode && p.poNumber && !isInvalidPo(p.poNumber, p.poStatus) && !isItemHpoUnlinked(p.itemCode, p.poNumber)) {
        if (directMapping[p.itemCode] && !directMapping[p.itemCode].includes(p.poNumber)) {
          directMapping[p.itemCode] += `, ${p.poNumber}`
        } else if (!directMapping[p.itemCode]) {
          directMapping[p.itemCode] = p.poNumber
        }
      }
    })
    hpoMapping.value = directMapping

    loadingProgress.value = 85
    loadingMessage.value = 'Memuat aktivitas...'

    // Fetch activity logs
    const shipmentIds = (shipData || []).map(s => s.id).filter(Boolean)
    if (shipmentIds.length > 0) {
      const { data: logsData } = await supabase
        .from('shipment_logs')
        .select('*')
        .in('shipment_id', shipmentIds)
        .order('created_at', { ascending: false })
        .limit(50)
      activityLogs.value = logsData || []
    }

    // Get current user
    const { data: { user } } = await supabase.auth.getUser()
    currentUser.value = user

    const linkData = await supabase.from('so_tracking_links').select('unique_code').eq('so_id', String(resolvedSoId.value)).maybeSingle()
    uniqueTrackingCode.value = linkData.data?.unique_code || null

    soDetail.value = {
      id: d.id,
      number: d.number,
      client: d.customer?.name || '-',
      po_number: d.poNumber || '-',
      project: extractProjectFromText(d.description) || '-',
      date: d.transDateView || d.transDate,
      total_amount: d.totalAmount,
      sub_total: d.subTotal,
      tax_amount: d.tax1Amount,
      status_global: d.statusName,
      to_address: d.toAddress,
      notes: d.description,
      attachments: d.attachments || d.documents || d.files || d.fileList || [],
      raw_accurate_data: d,
      items: (sortedItems.length > 0 ? sortedItems.map(item => {
        const code = item.item?.no || '-'
        const seq = item.seq || 0
        // Find by code AND sequence to avoid split row overlap (ignore invalid/draft/unlinked PO shipments)
        const myShipments = shipmentList.value
          .filter(s => !isInvalidPo(s.hpo_number) && !isUnlinkedShipment(s))
          .filter(s => {
            const sCode = (s.item_code || '').trim().toUpperCase()
            const targetCode = (code || '').trim().toUpperCase()
            return sCode === targetCode && (s.item_seq === seq || s.item_seq == null)
          })
        
        const qty_order = item.quantity || 0
        const qty_shipped = item.shipQuantity || 0
        const qty_remaining = qty_order - qty_shipped

        // Sort myShipments to prioritize shipments with a non-null HPO number.
        // If qty_remaining > 0, prioritize active in-progress shipments over already-arrived ones!
        const sortedMyShipments = [...myShipments].sort((a, b) => {
          const aHasHpo = a.hpo_number ? 1 : 0
          const bHasHpo = b.hpo_number ? 1 : 0
          if (aHasHpo !== bHasHpo) return bHasHpo - aHasHpo // non-null HPO first

          if (qty_remaining > 0) {
            const aIsActive = !['Already in Hokiindo Raya', 'Completed'].includes(a.current_status) && !a.hokiindo_date ? 1 : 0
            const bIsActive = !['Already in Hokiindo Raya', 'Completed'].includes(b.current_status) && !b.hokiindo_date ? 1 : 0
            if (aIsActive !== bIsActive) return bIsActive - aIsActive // active in-progress shipment first!
          }

          const aTime = a.updated_at ? new Date(a.updated_at).getTime() : 0
          const bTime = b.updated_at ? new Date(b.updated_at).getTime() : 0
          return bTime - aTime // latest updated first
        })
        const myShipment = sortedMyShipments[0] || {} 
        const shipmentWithNote = [...myShipments]
          .filter(s => !isUnlinkedShipment(s) && s.admin_notes && !s.admin_notes.includes('Auto-synced') && !s.admin_notes.includes('Auto-created'))
          .sort((a, b) => new Date(b.updated_at || b.created_at || 0) - new Date(a.updated_at || a.created_at || 0))[0]
        const resolvedLogisticsNote = shipmentWithNote?.admin_notes || myShipment.admin_notes || null
        
        // --- LOGIC PERHITUNGAN STOCK & TO ORDER (REVISI) ---
        const note = item.detailNotes || ''
        const stockInfo = parseStockFromNote(note)
        
        let qty_stock_admin = 0;
        let qty_to_order = 0;
        let isReadyAdmin = stockInfo.isReady;

        if (stockInfo.isReady) {
            // JIKA READY: Stock dianggap PENUH (sesuai Order), To Order = 0
            qty_stock_admin = qty_order;
            qty_to_order = 0;
        } else if (stockInfo.hasInfo) {
            // JIKA ADA ANGKA: Stock sesuai angka, To Order = Order - Stock
            qty_stock_admin = stockInfo.qty;
            qty_to_order = Math.max(0, qty_order - qty_stock_admin);
        } else {
            // JIKA TIDAK ADA INFO: Default Stock 0, To Order = Full Order
            qty_stock_admin = 0;
            qty_to_order = qty_order;
        }

        const unit_price = Number(item.unitPrice) || 0
        const rawDiscStr = item.itemDiscPercent !== undefined && item.itemDiscPercent !== null ? String(item.itemDiscPercent).trim() : ''
        const disc_percent = (rawDiscStr && rawDiscStr !== '0' && rawDiscStr !== '0.0') ? rawDiscStr : ''
        const disc_cash = Number(item.itemCashDiscount) || 0
        let total_price = Number(item.totalPrice)
        if (isNaN(total_price) || (total_price === 0 && unit_price > 0 && qty_order > 0)) {
          let net = unit_price * qty_order
          if (disc_percent) {
            const parts = disc_percent.split('+').map(p => parseFloat(p.trim())).filter(n => !isNaN(n) && n > 0)
            for (const pct of parts) {
              net = net * (1 - pct / 100)
            }
          }
          total_price = Math.max(0, net - disc_cash)
        }

        const net_unit_price = qty_order > 0 ? (total_price / qty_order) : unit_price

        return {
          code: code,
          seq: seq,
          name: item.item?.name || item.detailName,
          unit: item.itemUnit?.name || 'Pcs',
          
          qty_order: qty_order,
          qty_shipped: qty_shipped,
          qty_remaining: qty_remaining,

          unit_price: unit_price,
          net_unit_price: net_unit_price,
          disc_percent: disc_percent,
          disc_cash: disc_cash,
          total_price: total_price,
          
          parsed_stock_qty: isReadyAdmin ? qty_stock_admin : qty_stock_admin, // Tampilkan Angka
          qty_to_order: qty_to_order, 
          
          admin_note: note,
          parsed_has_info: stockInfo.hasInfo,
          order_suggestion: qty_to_order,

          is_fully_shipped: qty_remaining <= 0,
          
          shipments_data: myShipments, // Array of all shipments for this item (multi-PO support)
          
          logistics_status: myShipment.current_status || 'Pending Process', 
          logistics_hpo: (myShipment.hpo_number && !isInvalidPo(myShipment.hpo_number)) ? myShipment.hpo_number : null,
          logistics_date: myShipment.status_date || myShipment.updated_at || null, 
          logistics_id: myShipment.id || null,
          logistics_hdo: myShipment.hpo_number && ['On Delivery','Completed'].includes(myShipment.current_status) ? myShipment.hpo_number : null,
          logistics_note: resolvedLogisticsNote,
          
          // Logistics date fields
          exwork_date: myShipment.exwork_date || null,
          eta_date: myShipment.eta_date || null,
          dunex_date: myShipment.dunex_date || null,
          hokiindo_date: myShipment.hokiindo_date || null,
          ready_date: myShipment.ready_date || null,
          exwork_waiting: myShipment.exwork_waiting || false
        }
      }) : (hpoDetails.value || []).map((poItem, idx) => ({
        code: poItem.itemCode || '-',
        seq: idx + 1,
        name: poItem.itemName || poItem.itemCode || '-',
        unit: 'Pcs',
        qty_order: poItem.quantity || 0,
        qty_shipped: 0,
        qty_remaining: poItem.quantity || 0,
        parsed_stock_qty: 0,
        qty_to_order: 0,
        admin_note: poItem.description || '',
        parsed_has_info: false,
        order_suggestion: 0,
        is_fully_shipped: false,
        shipments_data: [],
        logistics_status: 'On Order',
        logistics_hpo: poItem.poNumber || null,
        logistics_date: poItem.poDate || null,
        logistics_id: null,
        logistics_hdo: null,
        logistics_note: poItem.vendorName ? `PO: ${poItem.poNumber} (${poItem.vendorName})` : `PO: ${poItem.poNumber}`,
        exwork_date: null,
        eta_date: null,
        dunex_date: null,
        hokiindo_date: null,
        ready_date: null,
        exwork_waiting: false
      }))).map(item => {
        // Debug log for Hold by Customer items
        if (item.logistics_status === 'Hold by Customer') {
          console.log('🔍 Found Hold item:', item.code, 'Status:', item.logistics_status, 'Notes:', item.logistics_note)
        }
        return item
      }),
      shipments: history.filter(h => h.historyType === 'DO').map(h => ({ no: h.historyNumber, date: h.historyDate, status: h.approvalStatus })),
      invoices: history.filter(h => h.historyType === 'SI').map(h => ({ no: h.historyNumber, date: h.historyDate, status: h.approvalStatus }))
    }
    await fetchCartItems()
    fetchLinkedHpb()

    // 1. Sync HDO items if shipments exist in soDetail
    if (soDetail.value?.shipments && soDetail.value.shipments.length > 0) {
      const doList = soDetail.value.shipments.map(s => s.no).filter(Boolean)
      if (doList.length > 0) {
        fetchHdoInBackground(doList)
      }
    }

    // 2. Fetch HPOs and HRIs (Penerimaan Barang) from Accurate in background
    if (soDetail.value?.number) {
      fetchHpoInBackground(soDetail.value.number)
      fetchHriInBackground(soDetail.value.number)
    }

  } catch (err) {
    console.error("Fetch Error:", err)
    errorMessage.value = err.message || "Terjadi kesalahan tidak diketahui."
    // router.push('/sales-orders')
  } finally {
    loadingProgress.value = 100
    isLoading.value = false
    
    // Auto scroll if highlight param exists
    if (route.query.highlight) {
        setTimeout(() => {
            const el = document.getElementById(`item-${route.query.highlight}`)
            if (el) {
                el.scrollIntoView({ behavior: 'smooth', block: 'center' })
            }
        }, 500)
    }

    // Set search query from URL param if present
    if (route.query.search) {
        itemSearchQuery.value = route.query.search
    }

    // Load discussions for this HSO
    fetchDiscussions()
    initDiscussionsRealtime()
  }
}

// ==========================================
// --- FORUM DISKUSI & PROGRESS HSO ---
// ==========================================
const discussions = ref([])
const isLoadingDiscussions = ref(false)
const isPostingDiscussion = ref(false)
const discussionFilterStatus = ref('ALL')
const discussionFilterItem = ref('ALL')
const teamUsers = ref([])
const showMentionPicker = ref(false)
let discussionsChannel = null

const newDiscussion = ref({
  message: '',
  item_code: '',
  progress_status: 'PROGRESS',
  tagged_emails: []
})

// --- SEARCH SELECT TERKAIT BARANG ---
const isDiscussionItemSelectOpen = ref(false)
const discussionItemSearchQuery = ref('')
const discussionItemSelectContainerRef = ref(null)
const discussionItemSearchInputRef = ref(null)

const selectedDiscussionItem = computed(() => {
  if (!newDiscussion.value.item_code) return null
  return (soDetail.value?.items || []).find(it => it.code === newDiscussion.value.item_code)
})

const filteredDiscussionItems = computed(() => {
  const list = soDetail.value?.items || []
  const q = discussionItemSearchQuery.value.trim().toLowerCase()
  if (!q) return list
  return list.filter(it => 
    (it.code && it.code.toLowerCase().includes(q)) ||
    (it.name && it.name.toLowerCase().includes(q)) ||
    (it.admin_note && it.admin_note.toLowerCase().includes(q))
  )
})

const toggleItemSelect = () => {
  isDiscussionItemSelectOpen.value = !isDiscussionItemSelectOpen.value
  if (isDiscussionItemSelectOpen.value) {
    discussionItemSearchQuery.value = ''
    setTimeout(() => {
      discussionItemSearchInputRef.value?.focus()
    }, 50)
  }
}

const selectDiscussionItem = (code) => {
  newDiscussion.value.item_code = code || ''
  isDiscussionItemSelectOpen.value = false
  discussionItemSearchQuery.value = ''
}

// --- INLINE @MENTION AUTOCOMPLETE & RICH TEXT STATE ---
const editorRef = ref(null)
const isEditorEmpty = ref(true)
const showInlineMention = ref(false)
const mentionSearchQuery = ref('')
const activeMentionIndex = ref(0)
const inlineMentionRef = ref(null)
const mentionPickerContainerRef = ref(null)

const execFormat = (command, value = null) => {
  if (editorRef.value) {
    editorRef.value.focus()
  }
  try {
    document.execCommand(command, false, value)
  } catch (e) {
    console.warn('execCommand error:', e)
  }
  handleEditorInput()
}

const toggleHighlight = () => {
  if (editorRef.value) editorRef.value.focus()
  try {
    const ok = document.execCommand('hiliteColor', false, '#fef08a')
    if (!ok) document.execCommand('backColor', false, '#fef08a')
  } catch (e) {
    document.execCommand('backColor', false, '#fef08a')
  }
  handleEditorInput()
}

const insertLink = () => {
  if (editorRef.value) editorRef.value.focus()
  const url = prompt('Masukkan URL Link (contoh: https://...):')
  if (url) {
    execFormat('createLink', url)
  }
}

const filteredMentionUsers = computed(() => {
  const q = mentionSearchQuery.value.trim().toLowerCase()
  if (!q) return teamUsers.value
  return teamUsers.value.filter(u => 
    (u.name && u.name.toLowerCase().includes(q)) ||
    (u.email && u.email.toLowerCase().includes(q)) ||
    (u.role && u.role.toLowerCase().includes(q))
  )
})

const handleEditorInput = () => {
  if (!editorRef.value) {
    isEditorEmpty.value = true
    return
  }
  const rawText = editorRef.value.innerText || ''
  const clean = rawText.replace(/[\s\u00A0]/g, '')
  isEditorEmpty.value = clean.length === 0
  newDiscussion.value.message = editorRef.value.innerHTML

  // Deteksi jika kursor tepat setelah tanda @ atau @query dalam contenteditable
  const sel = window.getSelection()
  if (sel && sel.rangeCount > 0) {
    const range = sel.getRangeAt(0)
    const node = range.startContainer
    if (node && node.nodeType === Node.TEXT_NODE) {
      const textBefore = node.textContent.slice(0, range.startOffset)
      const match = textBefore.match(/(?:^|\s)@([a-zA-Z0-9._-]*)$/)
      if (match) {
        showInlineMention.value = true
        mentionSearchQuery.value = match[1] || ''
        activeMentionIndex.value = 0
        return
      }
    }
  }
  showInlineMention.value = false
  mentionSearchQuery.value = ''
}

const handleEditorInputNextTick = () => {
  nextTick(() => {
    handleEditorInput()
  })
}

const handleEditorKeydown = (e) => {
  if (!showInlineMention.value || filteredMentionUsers.value.length === 0) {
    return
  }

  if (e.key === 'ArrowDown') {
    e.preventDefault()
    activeMentionIndex.value = (activeMentionIndex.value + 1) % filteredMentionUsers.value.length
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    activeMentionIndex.value = (activeMentionIndex.value - 1 + filteredMentionUsers.value.length) % filteredMentionUsers.value.length
  } else if (e.key === 'Enter' || e.key === 'Tab') {
    e.preventDefault()
    const targetUser = filteredMentionUsers.value[activeMentionIndex.value]
    if (targetUser) selectMentionUser(targetUser)
  } else if (e.key === 'Escape') {
    e.preventDefault()
    showInlineMention.value = false
  }
}

const selectMentionUser = (user) => {
  if (!user || !editorRef.value) return
  editorRef.value.focus()

  const sel = window.getSelection()
  if (sel && sel.rangeCount > 0) {
    const range = sel.getRangeAt(0)
    const node = range.startContainer
    if (node && node.nodeType === Node.TEXT_NODE) {
      const text = node.textContent
      const offset = range.startOffset
      const atIdx = text.slice(0, offset).lastIndexOf('@')
      if (atIdx !== -1) {
        range.setStart(node, atIdx)
        range.setEnd(node, offset)
        range.deleteContents()
      }
    }

    const mentionSpan = document.createElement('span')
    mentionSpan.className = 'inline-flex items-center px-1.5 py-0.5 mx-0.5 rounded font-bold text-xs bg-blue-50 text-blue-600 dark:bg-blue-950/60 dark:text-blue-300 border border-blue-200 dark:border-blue-800'
    mentionSpan.setAttribute('contenteditable', 'false')
    mentionSpan.setAttribute('data-email', user.email)
    mentionSpan.textContent = `@${user.name}`

    const spaceNode = document.createTextNode('\u00A0')

    range.insertNode(spaceNode)
    range.insertNode(mentionSpan)

    range.setStartAfter(spaceNode)
    range.setEndAfter(spaceNode)
    sel.removeAllRanges()
    sel.addRange(range)
  } else {
    editorRef.value.innerHTML += `&nbsp;<span class="inline-flex items-center px-1.5 py-0.5 mx-0.5 rounded font-bold text-xs bg-blue-50 text-blue-600 border border-blue-200" contenteditable="false" data-email="${user.email}">@${user.name}</span>&nbsp;`
  }

  if (!newDiscussion.value.tagged_emails.includes(user.email)) {
    newDiscussion.value.tagged_emails.push(user.email)
  }

  newDiscussion.value.message = editorRef.value.innerHTML
  const rawText = editorRef.value ? editorRef.value.innerText || '' : ''
  isEditorEmpty.value = rawText.replace(/[\s\u00A0]/g, '').length === 0
  showInlineMention.value = false
  mentionSearchQuery.value = ''
}

const triggerMentionFromButton = () => {
  if (!editorRef.value) return
  editorRef.value.focus()

  const sel = window.getSelection()
  if (sel && sel.rangeCount > 0) {
    const range = sel.getRangeAt(0)
    const atNode = document.createTextNode('@')
    range.insertNode(atNode)
    range.setStartAfter(atNode)
    range.setEndAfter(atNode)
    sel.removeAllRanges()
    sel.addRange(range)
  } else {
    editorRef.value.innerHTML += '@'
  }

  showInlineMention.value = true
  mentionSearchQuery.value = ''
  activeMentionIndex.value = 0
  newDiscussion.value.message = editorRef.value.innerHTML
  const rawText = editorRef.value ? editorRef.value.innerText || '' : ''
  isEditorEmpty.value = rawText.replace(/[\s\u00A0]/g, '').length === 0
}

const handleClickOutsideDiscussion = (e) => {
  if (discussionItemSelectContainerRef.value && !discussionItemSelectContainerRef.value.contains(e.target)) {
    isDiscussionItemSelectOpen.value = false
  }
  if (inlineMentionRef.value && !inlineMentionRef.value.contains(e.target) && editorRef.value !== e.target) {
    showInlineMention.value = false
  }
  if (mentionPickerContainerRef.value && !mentionPickerContainerRef.value.contains(e.target)) {
    showMentionPicker.value = false
  }
}

const discussionCategories = [
  { value: 'PROGRESS', label: 'Progress', icon: '🚀', activeClass: 'bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300 border-emerald-300 dark:border-emerald-700 shadow-xs' },
  { value: 'QUESTION', label: 'Pertanyaan', icon: '❓', activeClass: 'bg-blue-50 dark:bg-blue-950/40 text-blue-700 dark:text-blue-300 border-blue-300 dark:border-blue-700 shadow-xs' },
  { value: 'LOGISTICS', label: 'Info Logistik', icon: '🚚', activeClass: 'bg-purple-50 dark:bg-purple-950/40 text-purple-700 dark:text-purple-300 border-purple-300 dark:border-purple-700 shadow-xs' },
  { value: 'ISSUE', label: 'Kendala / Urgent', icon: '⚠️', activeClass: 'bg-amber-50 dark:bg-amber-950/40 text-amber-700 dark:text-amber-300 border-amber-300 dark:border-amber-700 shadow-xs' }
]

const getCategoryStyle = (status) => {
  const cat = discussionCategories.find(c => c.value === status)
  return cat ? cat.activeClass : 'bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border-slate-200 dark:border-slate-700'
}

const getCategoryLabel = (status) => {
  const cat = discussionCategories.find(c => c.value === status)
  return cat ? `${cat.icon} ${cat.label}` : '🚀 Progress'
}

const formatUserName = (emailOrName) => {
  if (!emailOrName) return 'User'
  const str = String(emailOrName).trim()
  if (!str.includes('@')) {
    return str.charAt(0).toUpperCase() + str.slice(1)
  }
  const prefix = str.split('@')[0]
  const foundUser = (teamUsers.value || []).find(u => u.email && u.email.toLowerCase() === str.toLowerCase())
  if (foundUser?.name) return foundUser.name
  return prefix
    .split(/[._-]/)
    .filter(Boolean)
    .map(p => p.charAt(0).toUpperCase() + p.slice(1))
    .join(' ')
}

const formatDiscussionDate = (dateVal) => {
  if (!dateVal) return '-'
  try {
    const d = new Date(dateVal)
    if (isNaN(d.getTime())) return String(dateVal)
    const now = new Date()
    const diffMs = now - d
    const diffMinutes = Math.floor(diffMs / 60000)
    const diffHours = Math.floor(diffMinutes / 60)
    const diffDays = Math.floor(diffHours / 24)

    if (diffMinutes < 1) return 'Baru saja'
    if (diffMinutes < 60) return `${diffMinutes} menit lalu`
    if (diffHours < 24) return `${diffHours} jam lalu`
    if (diffDays < 7) return `${diffDays} hari lalu`

    const pad = (n) => String(n).padStart(2, '0')
    return `${pad(d.getDate())}/${pad(d.getMonth() + 1)}/${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}`
  } catch {
    return String(dateVal)
  }
}

const removeTaggedEmail = (email) => {
  newDiscussion.value.tagged_emails = (newDiscussion.value.tagged_emails || []).filter(e => e !== email)
}

const addTaggedUser = (userEmail) => {
  if (!newDiscussion.value.tagged_emails) newDiscussion.value.tagged_emails = []
  if (!newDiscussion.value.tagged_emails.includes(userEmail)) {
    newDiscussion.value.tagged_emails.push(userEmail)
  }
  showMentionPicker.value = false
}

// Compute threaded discussions (Parent topics with nested replies)
const discussionThreads = computed(() => {
  const parents = []
  const repliesMap = new Map()

  discussions.value.forEach(d => {
    let parentId = d.parent_id
    if (!parentId && typeof d.message === 'string') {
      const match = d.message.match(/<!--reply_to:([a-zA-Z0-9_-]+)-->/)
      if (match) parentId = match[1]
    }

    if (parentId) {
      if (!repliesMap.has(parentId)) repliesMap.set(parentId, [])
      repliesMap.get(parentId).push(d)
    } else {
      parents.push(d)
    }
  })

  // Sort parent topics: newest first
  parents.sort((a, b) => new Date(b.created_at) - new Date(a.created_at))

  return parents.map(p => {
    const reps = repliesMap.get(p.id) || []
    // Sort replies: chronological (oldest first)
    reps.sort((a, b) => new Date(a.created_at) - new Date(b.created_at))
    return {
      ...p,
      replies: reps
    }
  })
})

const filteredDiscussions = computed(() => {
  return discussionThreads.value
})

const canDeleteDiscussion = (d) => {
  if (!d) return false
  const myEmail = (currentUser.value?.email || localStorage.getItem('user_email') || '').toLowerCase().trim()
  const authorEmail = String(d.user_email || '').toLowerCase().trim()
  if (myEmail && authorEmail && myEmail === authorEmail) return true
  if (userRole?.value === 'ADMIN' || allowedModules?.value?.includes('sales-orders:write')) return true
  return false
}

const isDeletingDiscussion = ref({})

const deleteDiscussion = async (d, isReply = false) => {
  if (!d || !d.id) return
  const confirmMsg = isReply 
    ? 'Hapus balasan komentar ini?' 
    : 'Hapus pembahasan diskusi ini? Seluruh balasan di dalamnya juga akan terhapus.'
  if (!confirm(confirmMsg)) return

  isDeletingDiscussion.value[d.id] = true

  try {
    const { error } = await supabase
      .from('hso_discussions')
      .delete()
      .eq('id', d.id)

    if (error) {
      console.warn('DB delete note:', error)
    }

    if (!isReply) {
      try {
        await supabase
          .from('hso_discussions')
          .delete()
          .eq('parent_id', d.id)
      } catch {}
    }

    if (isReply) {
      discussions.value = discussions.value.filter(item => item.id !== d.id)
    } else {
      discussions.value = discussions.value.filter(item => {
        if (item.id === d.id) return false
        if (item.parent_id === d.id) return false
        if (typeof item.message === 'string' && item.message.includes(`<!--reply_to:${d.id}-->`)) return false
        return true
      })
    }

    saveLocalDiscussions()

  } catch (err) {
    console.error('Delete discussion error:', err)
    alert('Gagal menghapus: ' + err.message)
  } finally {
    isDeletingDiscussion.value[d.id] = false
  }
}

// Reply state and handlers
const activeReplyId = ref(null)
const replyTexts = ref({})
const replySubmitting = ref({})
const replyMentionPicker = ref({})

const toggleReplyForm = (discId) => {
  if (activeReplyId.value === discId) {
    activeReplyId.value = null
  } else {
    activeReplyId.value = discId
    if (!replyTexts.value[discId]) replyTexts.value[discId] = ''
    replyMentionPicker.value[discId] = false
  }
}

const addReplyMention = (discId, userEmail) => {
  const user = teamUsers.value.find(u => u.email === userEmail)
  const tagStr = user?.name ? `@${user.name} ` : `@${userEmail} `
  replyTexts.value[discId] = (replyTexts.value[discId] || '') + tagStr
  replyMentionPicker.value[discId] = false
}

const submitReply = async (parentDisc) => {
  const pId = parentDisc.id
  const rawMsg = (replyTexts.value[pId] || '').trim()
  if (!rawMsg) return

  replySubmitting.value[pId] = true

  try {
    const soIdStr = String(resolvedSoId.value || soDetail.value?.id || '')
    const soNumStr = String(soDetail.value?.number || routeId || '')
    const authorEmail = currentUser.value?.email || localStorage.getItem('user_email') || 'team@hokiindo.com'
    const authorName = formatUserName(authorEmail)

    const tagged = new Set()
    if (parentDisc.user_email && parentDisc.user_email !== authorEmail) {
      tagged.add(parentDisc.user_email)
    }

    const textLower = rawMsg.toLowerCase()
    teamUsers.value.forEach(u => {
      const uName = (u.name || '').toLowerCase()
      const uEmail = (u.email || '').toLowerCase()
      if (uName && (textLower.includes(`@${uName}`) || textLower.includes(uName))) {
        tagged.add(uEmail)
      }
    })

    const allTagged = [...tagged].filter(e => e && e.includes('@'))
    const formattedMsg = `<!--reply_to:${pId}-->${rawMsg}`

    const payload = {
      so_id: soIdStr,
      so_number: soNumStr,
      user_email: authorEmail,
      user_name: authorName,
      message: formattedMsg,
      item_code: parentDisc.item_code || null,
      item_name: parentDisc.item_name || null,
      progress_status: parentDisc.progress_status || 'PROGRESS',
      tagged_emails: allTagged,
      parent_id: pId,
      created_at: new Date().toISOString()
    }

    let newRow = null
    try {
      const { data, error } = await supabase
        .from('hso_discussions')
        .insert(payload)
        .select()
        .single()
      
      if (!error) {
        newRow = data
      } else if (error.message && error.message.includes('parent_id')) {
        const fallback = { ...payload }
        delete fallback.parent_id
        const resFallback = await supabase
          .from('hso_discussions')
          .insert(fallback)
          .select()
          .single()
        newRow = resFallback.data
      }
    } catch (e) {
      console.warn('Insert reply note:', e)
    }

    const createdRecord = newRow || { id: 'reply_' + Date.now(), ...payload }

    if (allTagged.length > 0) {
      const notifRows = allTagged.map(recipient => ({
        recipient_email: recipient,
        user_email: recipient,
        title: `Balasan di HSO ${soNumStr}`,
        message: `${authorName} membalas bahasan: "${rawMsg.slice(0, 100)}${rawMsg.length > 100 ? '...' : ''}"`,
        type: 'HSO_MENTION',
        link: `/sales-orders/${soNumStr.replace(/\//g, '-')}`,
        is_read: false,
        created_at: new Date().toISOString()
      }))

      try {
        await supabase.from('notifications').insert(notifRows)
      } catch (e) {}

      try {
        await supabase.functions.invoke('send-custom-email', {
          body: {
            to: allTagged,
            subject: `[HIR] Balasan Diskusi HSO ${soNumStr} dari ${authorName}`,
            html: `
              <div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; padding: 20px; color: #1e293b;">
                <div style="font-size: 16px; font-weight: 700; color: #dc2626; margin-bottom: 8px;">Balasan Baru di HSO ${soNumStr}</div>
                <p style="margin: 0 0 12px 0;"><strong>${authorName}</strong> membalas diskusi:</p>
                <div style="padding: 12px 16px; background-color: #f1f5f9; border-left: 4px solid #dc2626; border-radius: 4px; font-size: 14px; margin-bottom: 16px;">
                  ${rawMsg}
                </div>
                <a href="https://hso.hokiindo.co.id/sales-orders/${soNumStr.replace(/\//g, '-')}" style="display: inline-block; padding: 8px 16px; background-color: #dc2626; color: #ffffff; text-decoration: none; border-radius: 6px; font-weight: 600; font-size: 13px;">Buka HSO</a>
              </div>
            `,
            from_email: 'workspace@hokiindo.co.id',
            from_name: 'HIR Workspace'
          }
        })
      } catch {}
    }

    discussions.value = [...discussions.value, createdRecord]
    saveLocalDiscussions()

    replyTexts.value[pId] = ''
    activeReplyId.value = null
  } catch (err) {
    console.error('Submit reply error:', err)
    alert('Gagal mengirim balasan: ' + err.message)
  } finally {
    replySubmitting.value[pId] = false
  }
}

const formatDiscussionMessage = (text) => {
  if (!text) return ''
  let res = String(text).trim()

  // 1. Remove internal fallback reply marker
  res = res.replace(/<!--reply_to:[^>]+-->/g, '')

  // 2. Repair any legacy corrupted mention tag where regex matched inside data-email attribute
  res = res.replace(/data-email="([^"]*?)<span[^>]*>(@[^<]*?)<\/span>">/gi, 'data-email="$1$2">')

  const hasHtml = /<[a-z][\s\S]*>/i.test(res)
  if (!hasHtml) {
    res = res
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#039;')
      .replace(/\n/g, '<br>')

    for (const u of teamUsers.value) {
      if (u.name) {
        const reg = new RegExp(`(?<![a-zA-Z0-9_])@${u.name}\\b`, 'gi')
        res = res.replace(reg, `<span class="inline-flex items-center px-1.5 py-0.5 mx-0.5 rounded font-bold text-xs bg-blue-50 text-blue-600 dark:bg-blue-950/60 dark:text-blue-300 border border-blue-200 dark:border-blue-800">@${u.name}</span>`)
      }
    }
  }

  return res
}

const scrollToItem = (itemCode) => {
  if (!itemCode) return
  const el = document.getElementById(`item-${itemCode}`)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'center' })
    el.classList.add('ring-2', 'ring-amber-500', 'bg-amber-100/60', 'dark:bg-amber-950/40')
    setTimeout(() => {
      el.classList.remove('ring-2', 'ring-amber-500', 'bg-amber-100/60', 'dark:bg-amber-950/40')
    }, 2500)
  }
}

const fetchTeamUsers = async () => {
  try {
    const { data, error } = await supabase
      .from('user_access')
      .select('id, email, notification_email, role')
      .order('email')
    if (!error && data && data.length > 0) {
      teamUsers.value = data.map(u => ({
        id: u.id,
        email: u.email,
        notification_email: u.notification_email || u.email,
        name: formatUserName(u.email),
        role: u.role || 'Team'
      }))
    } else {
      teamUsers.value = [
        { id: '1', email: 'david@hokiindo.com', notification_email: 'david@hokiindo.com', name: 'David Theodore', role: 'Management' },
        { id: '2', email: 'sales@hokiindo.com', notification_email: 'sales@hokiindo.com', name: 'Sales Team', role: 'Sales' },
        { id: '3', email: 'purchasing@hokiindo.com', notification_email: 'purchasing@hokiindo.com', name: 'Purchasing', role: 'Purchasing' },
        { id: '4', email: 'logistik@hokiindo.com', notification_email: 'logistik@hokiindo.com', name: 'Logistik', role: 'Logistics' }
      ]
    }
  } catch (err) {
    console.warn('Fetch team users error:', err)
  }
}

const loadLocalDiscussions = () => {
  const soIdStr = String(resolvedSoId.value || soDetail.value?.id || '')
  const soNumStr = String(soDetail.value?.number || routeId || '').replace(/-/g, '/')
  const routeNumStr = String(routeId || '')

  const keys = [
    soIdStr ? `hso_discussions_${soIdStr}` : null,
    soNumStr ? `hso_discussions_${soNumStr}` : null,
    routeNumStr ? `hso_discussions_${routeNumStr}` : null,
    (soIdStr || soNumStr) ? `hso_discussions_${soIdStr || soNumStr}` : null
  ].filter(Boolean)

  for (const k of keys) {
    const cached = localStorage.getItem(k)
    if (cached) {
      try {
        const arr = JSON.parse(cached)
        if (Array.isArray(arr) && arr.length > 0) {
          const map = new Map()
          arr.forEach(d => map.set(d.id, d))
          discussions.value.forEach(d => {
            if (!map.has(d.id)) map.set(d.id, d)
          })
          discussions.value = Array.from(map.values())
          break
        }
      } catch {}
    }
  }
}

const saveLocalDiscussions = () => {
  const soIdStr = String(resolvedSoId.value || soDetail.value?.id || '')
  const soNumStr = String(soDetail.value?.number || routeId || '').replace(/-/g, '/')
  const routeNumStr = String(routeId || '')
  const dataStr = JSON.stringify(discussions.value)

  try {
    if (soIdStr) localStorage.setItem(`hso_discussions_${soIdStr}`, dataStr)
    if (soNumStr) localStorage.setItem(`hso_discussions_${soNumStr}`, dataStr)
    if (routeNumStr) localStorage.setItem(`hso_discussions_${routeNumStr}`, dataStr)
  } catch {}
}

const fetchDiscussions = async () => {
  loadLocalDiscussions()

  // Only show loader if there is zero discussions in memory/cache
  if (discussions.value.length === 0) {
    isLoadingDiscussions.value = true
  }

  const soIdStr = String(resolvedSoId.value || soDetail.value?.id || '')
  const soNumStr = String(soDetail.value?.number || routeId || '').replace(/-/g, '/')
  const routeNumStr = String(routeId || '')

  try {
    let query = supabase.from('hso_discussions').select('*')
    if (soIdStr && soNumStr) {
      query = query.or(`so_id.eq.${soIdStr},so_number.eq.${soNumStr}`)
    } else if (soIdStr) {
      query = query.eq('so_id', soIdStr)
    } else if (soNumStr) {
      query = query.eq('so_number', soNumStr)
    }

    const fetchPromise = query.order('created_at', { ascending: false })
    const timeoutPromise = new Promise((_, reject) => 
      setTimeout(() => reject(new Error('Fetch timeout')), 5000)
    )

    const { data, error } = await Promise.race([fetchPromise, timeoutPromise])
    
    if (error) {
      console.warn('Discussions fetch notice:', error)
      loadLocalDiscussions()
    } else if (Array.isArray(data)) {
      const mergedMap = new Map()
      data.forEach(d => mergedMap.set(d.id, d))
      discussions.value.forEach(d => {
        if (!mergedMap.has(d.id)) mergedMap.set(d.id, d)
      })
      discussions.value = Array.from(mergedMap.values())
      saveLocalDiscussions()
    }
  } catch (err) {
    console.warn('Error fetching discussions:', err)
    loadLocalDiscussions()
  } finally {
    isLoadingDiscussions.value = false
  }
}

const initDiscussionsRealtime = () => {
  const soIdStr = String(resolvedSoId.value || '')
  if (!soIdStr) return
  if (discussionsChannel) {
    supabase.removeChannel(discussionsChannel)
  }
  discussionsChannel = supabase
    .channel(`realtime_hso_discussions_${soIdStr}`)
    .on(
      'postgres_changes',
      { event: 'INSERT', schema: 'public', table: 'hso_discussions', filter: `so_id=eq.${soIdStr}` },
      (payload) => {
        if (payload.new) {
          const exists = discussions.value.some(d => d.id === payload.new.id)
          if (!exists) {
            discussions.value = [payload.new, ...discussions.value]
          }
        }
      }
    )
    .subscribe()
}

const submitDiscussion = async () => {
  const msg = (editorRef.value ? editorRef.value.innerHTML : newDiscussion.value.message).trim()
  if (!msg || isEditorEmpty.value) return
  isPostingDiscussion.value = true

  try {
    const soIdStr = String(resolvedSoId.value || soDetail.value?.id || '')
    const soNumStr = String(soDetail.value?.number || routeId || '')
    const authorEmail = currentUser.value?.email || localStorage.getItem('user_email') || 'team@hokiindo.com'
    const authorName = formatUserName(authorEmail)

    // Ekstrak semua @mentions dari pesan teks / html + tagged_emails
    const textMentions = []
    const msgLower = msg.toLowerCase()
    
    // 1. Ambil dari data-email attribute pada tag mention HTML
    const emailAttrRegex = /data-email="([^"]+)"/g
    let attrMatch
    while ((attrMatch = emailAttrRegex.exec(msg)) !== null) {
      const email = attrMatch[1].toLowerCase()
      if (!textMentions.includes(email)) textMentions.push(email)
    }

    // 2. Cek jika nama rekan tim atau email ada dalam pesan teks
    for (const u of teamUsers.value) {
      const uName = (u.name || '').toLowerCase()
      const uEmail = (u.email || '').toLowerCase()
      const uPrefix = uEmail.split('@')[0]

      if (
        (uName && msgLower.includes(`@${uName}`)) ||
        (uEmail && msgLower.includes(`@${uEmail}`)) ||
        (uPrefix && msgLower.includes(`@${uPrefix}`))
      ) {
        if (!textMentions.includes(u.email)) textMentions.push(u.email)
      }
    }

    // 3. Format @user@domain.com regex
    const mentionRegex = /@([a-zA-Z0-9._-]+@[a-zA-Z0-9._-]+\.[a-zA-Z0-9._-]+)/g
    let match
    while ((match = mentionRegex.exec(msg)) !== null) {
      const emailMatch = match[1].toLowerCase()
      if (!textMentions.includes(emailMatch)) textMentions.push(emailMatch)
    }

    const allTagged = Array.from(new Set([...(newDiscussion.value.tagged_emails || []), ...textMentions]))
    
    // Cari nama barang jika item_code dipilih
    const selItem = (soDetail.value?.items || []).find(i => i.code === newDiscussion.value.item_code)

    const payload = {
      so_id: soIdStr,
      so_number: soNumStr,
      item_code: newDiscussion.value.item_code || null,
      item_name: selItem ? (selItem.name || selItem.code) : null,
      user_email: authorEmail,
      user_name: authorName,
      message: msg,
      progress_status: newDiscussion.value.progress_status || 'PROGRESS',
      tagged_emails: allTagged
    }

    // 1. Simpan ke database hso_discussions
    const { data: newRow, error: errDisc } = await supabase
      .from('hso_discussions')
      .insert(payload)
      .select()
      .single()

    const createdRecord = newRow || { id: 'disc_' + Date.now(), ...payload, created_at: new Date().toISOString() }

    // 2. Catat juga di shipment_logs untuk jejak audit internal
    try {
      await supabase.from('shipment_logs').insert({
        status_name: `DISKUSI: ${payload.progress_status}`,
        notes: msg,
        user_email: authorEmail,
        action_detail: `[Forum] ${payload.item_code ? `Item ${payload.item_code}: ` : ''}${msg.slice(0, 100)}`
      })
    } catch (e) {
      console.warn('Shipment log note:', e)
    }

    // 3. Dispatch Notifikasi Web (In-App notifications table)
    if (allTagged.length > 0) {
      const notifRows = allTagged.map(recipient => ({
        recipient_email: recipient,
        user_email: recipient,
        title: `Mention di HSO ${soNumStr}`,
        message: `${authorName} menandai Anda di ${payload.item_code ? `item ${payload.item_code}` : 'diskusi HSO'}: "${msg.slice(0, 100)}${msg.length > 100 ? '...' : ''}"`,
        type: 'HSO_MENTION',
        link: `/sales-orders/${soNumStr.replace(/\//g, '-')}`,
        is_read: false,
        created_at: new Date().toISOString()
      }))

      try {
        await supabase.from('notifications').insert(notifRows)
      } catch (e) {
        console.warn('Notif insert note:', e)
      }

      // 4. Dispatch Notifikasi Email via Edge Function send-custom-email
      try {
        const catItem = discussionCategories.find(c => c.value === payload.progress_status)
        const categoryLabel = catItem ? `${catItem.icon} ${catItem.label}` : '🚀 Progress'
        const appOrigin = typeof window !== 'undefined' ? window.location.origin : 'https://hokiindo-operations.vercel.app'
        const soDetailUrl = `${appOrigin}/sales-orders/${soNumStr.replace(/\//g, '-')}`

        const emailSubject = `[HIR Workspace] ${authorName} menandai (@mention) Anda di HSO ${soNumStr}`
        const emailHtml = `
          <div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; background-color: #f8fafc; padding: 24px; color: #1e293b;">
            <div style="max-width: 600px; margin: 0 auto; background-color: #ffffff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 28px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);">
              
              <div style="border-bottom: 1px solid #f1f5f9; padding-bottom: 16px; margin-bottom: 20px; display: flex; align-items: center; justify-content: space-between;">
                <span style="font-size: 13px; font-weight: 800; color: #dc2626; letter-spacing: 0.5px;">HOKIINDO SYSTEM OPERATIONS</span>
                <span style="font-size: 11px; background: #fee2e2; color: #dc2626; padding: 3px 8px; border-radius: 6px; font-weight: 700;">HSO FORUM</span>
              </div>

              <div style="margin-bottom: 18px;">
                <h2 style="margin: 0 0 6px 0; font-size: 17px; font-weight: 700; color: #0f172a; line-height: 1.4;">
                  Anda ditandai (@mention) dalam Diskusi HSO
                </h2>
                <p style="margin: 0; font-size: 13px; color: #64748b;">
                  <strong>${authorName}</strong> (${authorEmail}) menandai Anda pada Sales Order <strong>${soNumStr}</strong>.
                </p>
              </div>

              <div style="background-color: #f8fafc; border: 1px solid #e2e8f0; border-radius: 8px; padding: 14px 16px; margin-bottom: 16px;">
                <table style="width: 100%; border-collapse: collapse; font-size: 12px;">
                  <tr>
                    <td style="padding: 4px 0; color: #64748b; width: 110px; font-weight: 600;">Nomor HSO:</td>
                    <td style="padding: 4px 0; color: #0f172a; font-weight: 700;">${soNumStr}</td>
                  </tr>
                  ${payload.item_code ? `
                  <tr>
                    <td style="padding: 4px 0; color: #64748b; font-weight: 600;">Terkait Barang:</td>
                    <td style="padding: 4px 0; color: #dc2626; font-weight: 700; font-family: monospace;">${payload.item_code}</td>
                  </tr>
                  ${payload.item_name ? `
                  <tr>
                    <td style="padding: 4px 0; color: #64748b; font-weight: 600;">Nama Barang:</td>
                    <td style="padding: 4px 0; color: #334155;">${payload.item_name}</td>
                  </tr>` : ''}
                  ` : `
                  <tr>
                    <td style="padding: 4px 0; color: #64748b; font-weight: 600;">Terkait Barang:</td>
                    <td style="padding: 4px 0; color: #0f172a;">🌐 Umum (Seluruh Pesanan HSO)</td>
                  </tr>`}
                  <tr>
                    <td style="padding: 4px 0; color: #64748b; font-weight: 600;">Kategori:</td>
                    <td style="padding: 4px 0; color: #0f172a; font-weight: 600;">${categoryLabel}</td>
                  </tr>
                </table>
              </div>

              <div style="margin-bottom: 22px;">
                <div style="font-size: 11px; font-weight: 700; text-transform: uppercase; color: #64748b; margin-bottom: 6px;">Isi Pesan Diskusi:</div>
                <div style="background-color: #fff7ed; border-left: 4px solid #f97316; padding: 12px 14px; border-radius: 4px; font-size: 13px; color: #1e293b; line-height: 1.5; white-space: pre-wrap;">
                  ${msg}
                </div>
              </div>

              <div style="text-align: center; margin-bottom: 20px;">
                <a href="${soDetailUrl}" target="_blank" style="display: inline-block; background-color: #dc2626; color: #ffffff; font-weight: 600; text-decoration: none; padding: 10px 24px; border-radius: 8px; font-size: 13px;">
                  Buka Detail HSO & Balas Pesan →
                </a>
              </div>

              <div style="border-top: 1px solid #f1f5f9; padding-top: 14px; font-size: 11px; color: #94a3b8; text-align: center;">
                Email notifikasi otomatis dari HIR Workspace (HSO PT Hokiindo Raya).
              </div>

            </div>
          </div>
        `

        await supabase.functions.invoke('send-custom-email', {
          body: {
            to: allTagged,
            subject: emailSubject,
            html: emailHtml,
            from_email: 'workspace@hokiindo.co.id',
            from_name: 'HIR Workspace'
          }
        })
      } catch (errEmail) {
        console.warn('Failed to send discussion mention email:', errEmail)
      }
    }

    // 5. Optimistically update local discussion list
    discussions.value = [createdRecord, ...discussions.value.filter(d => d.id !== createdRecord.id)]
    isLoadingDiscussions.value = false
    saveLocalDiscussions()

    // Reset form
    newDiscussion.value.message = ''
    if (editorRef.value) {
      editorRef.value.innerHTML = ''
    }
    isEditorEmpty.value = true
    newDiscussion.value.item_code = ''
    newDiscussion.value.tagged_emails = []
    showMentionPicker.value = false
    showInlineMention.value = false
  } catch (err) {
    console.error('Submit discussion error:', err)
    alert('Gagal mengirim diskusi: ' + err.message)
  } finally {
    isPostingDiscussion.value = false
    isLoadingDiscussions.value = false
  }
}

onMounted(() => {
  loadLocalDiscussions()
  fetchDetail()
  fetchTeamUsers()
  window.addEventListener('click', handleClickOutsideDiscussion)
})

// Auto-refetch when user navigates to another SO without leaving the component
watch(() => route.params.soNumber, (newVal, oldVal) => {
  if (newVal && newVal !== oldVal) {
    resolvedSoId.value = null
    fetchDetail()
  }
})

onUnmounted(() => {
  if (discussionsChannel) supabase.removeChannel(discussionsChannel)
  window.removeEventListener('click', handleClickOutsideDiscussion)
})

// ==========================================
// --- KESIMPULAN ALOKASI PRODUK & STOK RIIL ---
// ==========================================
const isAllocationModalOpen = ref(false)
const selectedAllocationItem = ref(null)
const isLoadingAllocation = ref(false)
const allocationData = ref(null)
const allocationError = ref(null)
const allocationCache = ref({})

// Helper: Check if string matches HSO or HSB format
const isSameHso = (a, b) => {
  if (!a || !b) return false
  if (isHsoNoteMatch(a, b) || isHsoNoteMatch(b, a)) return true
  const cleanA = String(a).replace(/[-_\s/]/g, '').toUpperCase()
  const cleanB = String(b).replace(/[-_\s/]/g, '').toUpperCase()
  return cleanA === cleanB
}

const openAllocationModal = async (item) => {
  if (!item) return
  selectedAllocationItem.value = item
  isAllocationModalOpen.value = true
  allocationError.value = null

  const sku = (item.code || '').trim()
  if (!sku) return

  // Return cached result if already fetched during this session
  if (allocationCache.value[sku]) {
    allocationData.value = allocationCache.value[sku]
    return
  }

  isLoadingAllocation.value = true
  allocationData.value = null
  allocationError.value = null

  try {
    const currentHsoNumber = soDetail.value?.number || routeId || ''

    // Helper functions for safe fetching without PostgrestBuilder .catch issues
    const fetchStock = async () => {
      try {
        const { data, error } = await supabase.functions.invoke('get-stock-availability', {
          body: { item_code: sku }
        })
        if (error) {
          console.warn('get-stock-availability invoke notice:', error)
          return null
        }
        return data?.data || null
      } catch (err) {
        console.warn('get-stock-availability catch:', err)
        return null
      }
    }

    const fetchCatalogItem = async () => {
      try {
        const { data, error } = await supabase
          .from('accurate_items')
          .select('*')
          .ilike('item_no', `%${sku}%`)
          .order('item_no', { ascending: true })
          .limit(1)
          .maybeSingle()
        if (error) console.warn('accurate_items fetch notice:', error)
        return data || null
      } catch (err) {
        console.warn('accurate_items catch:', err)
        return null
      }
    }

    const fetchPoItems = async () => {
      try {
        const { data, error } = await supabase
          .from('accurate_purchase_order_items')
          .select(`
            id, po_id, item_code, item_name, quantity, unit_name, detail_notes, hso_number,
            po:accurate_purchase_orders(id, number, vendor_name, trans_date, status_name)
          `)
          .ilike('item_code', `%${sku}%`)
        if (error) console.warn('accurate_purchase_order_items fetch notice:', error)
        return data || []
      } catch (err) {
        console.warn('accurate_purchase_order_items catch:', err)
        return []
      }
    }

    const [accurateData, catalogItem, poItems] = await Promise.all([
      fetchStock(),
      fetchCatalogItem(),
      fetchPoItems()
    ])

    // Stock quantities from Accurate
    const stockWarehouse = accurateData?.stock_warehouse ?? catalogItem?.stock_quantity ?? item.parsed_stock_qty ?? 0
    const stockAvailableAts = accurateData?.stock_available ?? catalogItem?.available_to_sell ?? 0
    const stockOrdered = accurateData?.stock_ordered ?? 0

    // References: HSO list
    const hsoMap = {}
    const references = accurateData?.references || []

    references
      .filter(r => r.type === 'SO')
      .forEach(r => {
        const soNum = (r.no_referensi || '').trim()
        if (!soNum) return
        const isCurrent = isSameHso(soNum, currentHsoNumber)
        hsoMap[soNum] = {
          so_number: soNum,
          customer_name: r.nama_referensi || '-',
          trans_date: r.tgl_estimasi || '-',
          qty_order: r.dijual || 0,
          sisa_alokasi: r.sisa_alokasi !== undefined ? r.sisa_alokasi : (r.is_fulfilled ? 0 : r.dijual),
          is_fulfilled: r.is_fulfilled ?? false,
          status_name: r.status_item || (r.is_fulfilled ? 'Sudah Terkirim' : 'Alokasi Aktif'),
          is_current: isCurrent,
          hpos: []
        }
      })

    // Include current HSO if not yet in map
    const hasCurrentInMap = Object.values(hsoMap).some(h => h.is_current)
    if (!hasCurrentInMap) {
      hsoMap[currentHsoNumber] = {
        so_number: currentHsoNumber,
        customer_name: soDetail.value?.client || '-',
        trans_date: soDetail.value?.date || '-',
        qty_order: item.qty_order || 0,
        sisa_alokasi: item.qty_remaining || 0,
        is_fulfilled: item.qty_remaining <= 0,
        status_name: item.qty_remaining <= 0 ? 'Sudah Terkirim' : 'Perlu Pengiriman',
        is_current: true,
        hpos: []
      }
    }

    // Attach HPO numbers to corresponding HSOs
    poItems.forEach(poi => {
      const hsoRef = (poi.hso_number || poi.detail_notes || '').trim()
      const poNum = poi.po?.number || ''
      if (!poNum) return

      Object.values(hsoMap).forEach(hso => {
        if (hsoRef && (hsoRef.includes(hso.so_number) || hso.so_number.includes(hsoRef))) {
          if (!hso.hpos.includes(poNum)) hso.hpos.push(poNum)
        }
      })
    })

    // Process HPO list
    const hpoList = []
    const seenPos = new Set()

    references
      .filter(r => r.type === 'PO')
      .forEach(r => {
        const poNum = (r.no_referensi || '').trim()
        if (!poNum || seenPos.has(poNum)) return
        seenPos.add(poNum)

        const matchDbPo = poItems.find(p => p.po?.number === poNum)
        const poHsoRef = matchDbPo?.hso_number || matchDbPo?.detail_notes || ''
        const isForCurrent = isSameHso(poHsoRef, currentHsoNumber) || (item.logistics_hpo && item.logistics_hpo.includes(poNum))

        hpoList.push({
          po_number: poNum,
          vendor_name: r.nama_referensi || matchDbPo?.po?.vendor_name || 'PT. SIEMENS INDONESIA',
          trans_date: r.tgl_estimasi || matchDbPo?.po?.trans_date || '-',
          quantity: r.dipesan_total || r.dipesan || matchDbPo?.quantity || 0,
          quantity_received: r.sudah_diterima || 0,
          status_name: r.status_item || (r.is_fulfilled ? 'Sudah Diterima' : 'Sedang Dipesan'),
          is_fulfilled: r.is_fulfilled ?? false,
          hso_target: poHsoRef || '-',
          is_for_current: isForCurrent
        })
      })

    // Add any DB PO items not in Accurate references
    poItems.forEach(poi => {
      const poNum = poi.po?.number
      if (poNum && !seenPos.has(poNum)) {
        seenPos.add(poNum)
        const isForCurrent = isSameHso(poi.hso_number || poi.detail_notes, currentHsoNumber)
        hpoList.push({
          po_number: poNum,
          vendor_name: poi.po?.vendor_name || 'PT. SIEMENS INDONESIA',
          trans_date: poi.po?.trans_date || '-',
          quantity: poi.quantity || 0,
          quantity_received: 0,
          status_name: poi.po?.status_name || 'Open',
          is_fulfilled: false,
          hso_target: poi.hso_number || poi.detail_notes || '-',
          is_for_current: isForCurrent
        })
      }
    })

    // Intelligent Verdict Synthesis matching Accurate's actual allocations
    const currentHsoAlloc = Object.values(hsoMap).find(h => h.is_current)
    const currentReserved = currentHsoAlloc ? (currentHsoAlloc.sisa_alokasi || 0) : 0
    const otherHsos = Object.values(hsoMap).filter(h => !h.is_current && h.sisa_alokasi > 0)
    const otherAllocated = otherHsos.reduce((sum, h) => sum + (h.sisa_alokasi || 0), 0)
    const currentNeed = item.qty_remaining || (item.qty_order - item.qty_shipped) || 0
    const salesNote = (item.admin_note || '').toLowerCase()
    const saysNoStock = salesNote.includes('no stock') || salesNote.includes('kosong') || salesNote.includes('indent')

    // Physical stock in warehouse available for THIS HSO (after deducting what other HSOs reserve)
    const availableForThisHso = Math.max(0, stockWarehouse - otherAllocated)
    const takeableFromWarehouse = Math.min(availableForThisHso, currentNeed)

    let verdict = {
      type: 'NORMAL',
      title: 'Status Normal',
      color: 'slate',
      badge: 'STATUS NORMAL',
      summary: '',
      recommendation: '',
      canTakeStock: false,
      takeableQty: 0
    }

    if (stockWarehouse > 0 && availableForThisHso >= currentNeed) {
      if (currentReserved > 0 && otherAllocated === 0) {
        verdict = {
          type: 'READY_DEDICATED',
          title: 'BARANG READY DI GUDANG KHUSUS UNTUK HSO INI',
          color: 'emerald',
          badge: '🟢 READY STOK MILIK HSO INI',
          canTakeStock: true,
          takeableQty: takeableFromWarehouse,
          summary: `Di Accurate tercatat ada ${stockWarehouse} ${accurateData?.unit_name || 'Pcs'} fisik di gudang, dan seluruhnya (${currentReserved} ${accurateData?.unit_name || 'Pcs'}) memang tercatat direservasi untuk pesanan HSO ini (${currentHsoNumber} - ${soDetail.value?.client || '-'}). Tidak ada HSO lain yang mengambil atau mengunci stok ini.`,
          recommendation: `Barang 100% READY di gudang untuk dikirim ke pelanggan HSO ini! Segera proses pengiriman (surat jalan / HDO) atau klik tombol di bawah untuk update status logistik menjadi "Barang Ready / Siap Kirim".`
        }
      } else if (otherAllocated > 0) {
        verdict = {
          type: 'READY_PARTIAL_RESERVED',
          title: 'BARANG READY DI GUDANG UNTUK HSO INI (Alokasi Aman)',
          color: 'emerald',
          badge: '🟢 READY UNTUK HSO INI',
          canTakeStock: true,
          takeableQty: takeableFromWarehouse,
          summary: `Gudang fisik memiliki ${stockWarehouse} ${accurateData?.unit_name || 'Pcs'}. Setelah dikurangi alokasi HSO lain (${otherAllocated} ${accurateData?.unit_name || 'Pcs'}), masih ada ${availableForThisHso} ${accurateData?.unit_name || 'Pcs'} yang mencukupi seluruh kebutuhan HSO ini (${currentNeed} ${accurateData?.unit_name || 'Pcs'}).`,
          recommendation: `Kebutuhan ${currentNeed} ${accurateData?.unit_name || 'Pcs'} untuk HSO ini aman dan dapat langsung diproses pengirimannya.`
        }
      } else {
        verdict = {
          type: 'CAN_TAKE_STOCK',
          title: 'BISA DIAMBIL JADI STOK (Stok Bebas Tersedia)',
          color: 'emerald',
          badge: '🟢 BISA AMBIL STOK',
          canTakeStock: true,
          takeableQty: takeableFromWarehouse,
          summary: saysNoStock 
            ? `Keterangan Accurate tertulis "${item.admin_note}", TETAPI di Gudang Accurate ada ${stockWarehouse} ${accurateData?.unit_name || 'Pcs'} fisik (bebas tanpa reservasi HSO lain).`
            : `Tersedia ${availableForThisHso} ${accurateData?.unit_name || 'Pcs'} stok di gudang Accurate yang belum terikat pesanan lain.`,
          recommendation: `Kebutuhan HSO ini (${currentNeed} ${accurateData?.unit_name || 'Pcs'}) DAPAT LANGSUNG DIAMBIL DARI GUDANG tanpa perlu menunggu atau membuat PO baru! Klik tombol "Ambil Jadi Stok" di bawah.`
        }
      }
    } else if (stockWarehouse > 0 && availableForThisHso > 0 && availableForThisHso < currentNeed) {
      verdict = {
        type: 'PARTIAL_STOCK',
        title: 'BISA DIAMBIL SEBAGIAN DARI STOK GUDANG',
        color: 'teal',
        badge: '🟢 AMBIL SEBAGIAN STOK',
        canTakeStock: true,
        takeableQty: availableForThisHso,
        summary: `Gudang fisik memiliki ${stockWarehouse} ${accurateData?.unit_name || 'Pcs'}. Sebanyak ${availableForThisHso} ${accurateData?.unit_name || 'Pcs'} dapat dialokasikan untuk HSO ini (setelah dikurangi alokasi HSO lain sebesar ${otherAllocated} ${accurateData?.unit_name || 'Pcs'}). Kebutuhan HSO ini adalah ${currentNeed} ${accurateData?.unit_name || 'Pcs'}.`,
        recommendation: `Ambil ${availableForThisHso} ${accurateData?.unit_name || 'Pcs'} dari stok gudang terlebih dahulu untuk pengiriman bertahap lebih awal, dan sisanya (${currentNeed - availableForThisHso} ${accurateData?.unit_name || 'Pcs'}) dipesan melalui PO.`
      }
    } else if (stockWarehouse > 0 && availableForThisHso <= 0 && otherAllocated > 0) {
      const otherNames = otherHsos.map(h => `${h.so_number} (${h.customer_name})`).slice(0, 2).join(', ')
      verdict = {
        type: 'LOCKED_BY_OTHER',
        title: 'STOK FISIK ADA, TAPI TERIKAT HSO LAIN',
        color: 'amber',
        badge: '🟡 ALOKASI HSO LAIN',
        canTakeStock: false,
        takeableQty: 0,
        summary: `Gudang fisik memiliki ${stockWarehouse} ${accurateData?.unit_name || 'Pcs'}, namun seluruhnya (${otherAllocated} ${accurateData?.unit_name || 'Pcs'}) telah direservasi oleh pesanan lain: ${otherNames}.`,
        recommendation: `Cek apakah HSO lain tersebut masih menunggu pembayaran atau belum akan dikirim dalam waktu dekat. Jika memungkinkan, stok dapat dikoordinasikan untuk dialihkan ke HSO ini.`
      }
    } else if (hpoList.some(p => p.is_for_current && !p.is_fulfilled)) {
      const myPos = hpoList.filter(p => p.is_for_current).map(p => p.po_number).join(', ')
      verdict = {
        type: 'DEDICATED_PO',
        title: 'SEDANG DIPESAN KHUSUS UNTUK HSO INI',
        color: 'blue',
        badge: '🔵 PO MILIK HSO INI',
        canTakeStock: false,
        takeableQty: 0,
        summary: `Barang ini memang tidak ada stok gudang, namun SUDAH MEMILIKI PO VENDOR (${myPos}) yang secara spesifik tercatat untuk HSO ini (${currentHsoNumber}).`,
        recommendation: `Pengadaan sudah sesuai. Pantau jadwal kedatangan logistik (Ex-Works / ETA / Dunex) pada timeline di halaman depan.`
      }
    } else if (hpoList.some(p => !p.is_for_current && !p.is_fulfilled)) {
      const otherPos = hpoList.filter(p => !p.is_for_current).map(p => `${p.po_number} (untuk ${p.hso_target})`).slice(0, 2).join(', ')
      verdict = {
        type: 'PO_OTHER_HSO',
        title: 'ADA PO BERJALAN, TAPI MILIK HSO LAIN',
        color: 'purple',
        badge: '🟣 PO MILIK HSO LAIN',
        canTakeStock: false,
        takeableQty: 0,
        summary: `Terdapat PO vendor (${otherPos}), namun di Accurate tidak ditujukan untuk HSO ini.`,
        recommendation: `Barang ini BUKAN bagian dari PO tersebut. HSO ini tetap memerlukan pengadaan mandiri (HPB) atau konfirmasi alokasi ulang dengan purchasing.`
      }
    } else {
      verdict = {
        type: 'PURE_NO_STOCK',
        title: 'BENAR-BENAR NO STOCK & BELUM ADA PO',
        color: 'red',
        badge: '🔴 MURNI NO STOCK',
        canTakeStock: false,
        takeableQty: 0,
        summary: `Stok gudang 0, tidak ada stok bebas, dan belum ada PO pengadaan aktif di sistem.`,
        recommendation: `Keterangan "NO STOCK" dari sales adalah BENAR. Segera masukkan barang ini ke Rencana Pembelian (Cart / HPB).`
      }
    }

    const compiledData = {
      sku,
      itemName: accurateData?.item_name || catalogItem?.item_name || item.name,
      unit: accurateData?.unit_name || catalogItem?.unit_name || item.unit || 'Pcs',
      stockSummary: {
        warehouse: stockWarehouse,
        currentAllocated: currentReserved,
        otherAllocated: otherAllocated,
        availableForThisHso: availableForThisHso,
        availableToSell: accurateData?.stock_available ?? 0,
        ordered: stockOrdered
      },
      verdict,
      hsoAllocations: Object.values(hsoMap).sort((a, b) => (b.is_current ? 1 : 0) - (a.is_current ? 1 : 0)),
      hpoAllocations: hpoList.sort((a, b) => (b.is_for_current ? 1 : 0) - (a.is_for_current ? 1 : 0))
    }

    allocationData.value = compiledData
    allocationCache.value[sku] = compiledData

  } catch (err) {
    console.error('Error fetching allocation summary:', err)
    allocationError.value = err.message || 'Gagal memuat alokasi produk'
  } finally {
    isLoadingAllocation.value = false
  }
}

const takeStockForCurrentHso = () => {
  if (!selectedAllocationItem.value || !allocationData.value) return
  const item = selectedAllocationItem.value
  const available = allocationData.value.stockSummary.availableForThisHso
  const need = item.qty_remaining || (item.qty_order - item.qty_shipped) || 0
  const qtyToTake = Math.min(available, need)

  isAllocationModalOpen.value = false
  // Open the status modal for this item with ready status
  openActionModal(item)
  setTimeout(() => {
    if (formStatus.value?.hpoStatuses?.default) {
      formStatus.value.hpoStatuses.default.status = 'Barang Ready / Siap Kirim'
      formStatus.value.hpoStatuses.default.admin_notes = `[AMBIL STOK GUDANG] Diambil ${qtyToTake} ${allocationData.value.unit} dari stok gudang Accurate (Total Fisik: ${allocationData.value.stockSummary.warehouse} ${allocationData.value.unit}). Memenuhi kebutuhan ${item.code} siap kirim.`
    }
  }, 150)
}

const copyAllocationSummary = () => {
  if (!allocationData.value || !selectedAllocationItem.value) return
  const d = allocationData.value
  const item = selectedAllocationItem.value
  const hsoNum = soDetail.value?.number || routeId || '-'

  let text = `📦 *RINGKASAN ALOKASI & STOK BARANG*\n`
  text += `*SKU:* ${d.sku}\n`
  text += `*Nama Barang:* ${d.itemName}\n`
  text += `*HSO Terkait:* ${hsoNum} (${soDetail.value?.client || '-'})\n`
  text += `*Catatan Sales di SO:* ${item.admin_note || '-'}\n\n`
  text += `🎯 *KESIMPULAN:* ${d.verdict.title}\n`
  text += `${d.verdict.summary}\n`
  text += `👉 *Rekomendasi:* ${d.verdict.recommendation}\n\n`
  text += `📊 *Kondisi Stok Accurate:*\n`
  text += `• Fisik Gudang: ${d.stockSummary.warehouse} ${d.unit}\n`
  text += `• Alokasi HSO Ini: ${d.stockSummary.currentAllocated} ${d.unit}\n`
  text += `• Alokasi HSO Lain: ${d.stockSummary.otherAllocated} ${d.unit}\n`
  text += `• Siap Kirim HSO Ini: ${d.stockSummary.availableForThisHso} ${d.unit}\n`
  if (d.stockSummary.ordered > 0) {
    text += `• Sedang Dipesan (PO): ${d.stockSummary.ordered} ${d.unit}\n`
  }
  text += '\n'
  
  if (d.hsoAllocations.length > 0) {
    text += `🏢 *Alokasi HSO (${d.hsoAllocations.length} Pesanan):*\n`
    d.hsoAllocations.slice(0, 5).forEach(h => {
      text += `• ${h.so_number}: ${h.qty_order} ${d.unit} (Sisa: ${h.sisa_alokasi}) - ${h.customer_name} [${h.is_current ? 'HSO INI' : 'HSO LAIN'}]\n`
    })
    text += '\n'
  }

  if (d.hpoAllocations.length > 0) {
    text += `🚚 *PO Pengadaan Vendor (${d.hpoAllocations.length} PO):*\n`
    d.hpoAllocations.slice(0, 3).forEach(p => {
      text += `• ${p.po_number}: ${p.quantity} ${d.unit} - ${p.status_name} [${p.is_for_current ? 'Untuk HSO Ini' : `Untuk ${p.hso_target}`}]\n`
    })
  }

  navigator.clipboard.writeText(text.trim()).then(() => {
    alert('Ringkasan alokasi produk berhasil disalin ke clipboard! Siap dikirim ke WhatsApp/Slack.')
  }).catch(() => {
    alert('Gagal menyalin ke clipboard.')
  })
}


const formatCurrency = (val) => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0, maximumFractionDigits: 0 }).format(val || 0)
const fulfillmentPercentage = (items) => {
  if (!items || items.length === 0) return 0
  const total = items.reduce((acc, i) => acc + i.qty_order, 0)
  const shipped = items.reduce((acc, i) => acc + i.qty_shipped, 0)
  return total === 0 ? 0 : Math.round((shipped / total) * 100)
}

// Step 1: strict note match (STOCK→STOCK, NO STOCK→NO STOCK)
// Step 2: fallback to any HDO containing this item IF Accurate says it's shipped
const getHdosForItem = (item) => {
  if (!soDetail.value?.shipments || soDetail.value.shipments.length === 0) return []
  
  const itemNoteType = getNoteType(item.admin_note)
  const sameCodeSoItems = soDetail.value?.items
    ? soDetail.value.items.filter(i => i.code === item.code)
    : []
  const hasMultipleRows = sameCodeSoItems.length > 1
  
  // Step 1: Strict note-type matching
  const strictMatches = soDetail.value.shipments.filter(shipment => {
    if (!shipment.items) return false
    return shipment.items.some(i => {
      if (i.code !== item.code) return false
      
      if (hasMultipleRows) {
        const doItemNoteType = getNoteType(i.note)
        // Both notes must be known and equal (STOCK=STOCK or NO STOCK=NO STOCK)
        if (itemNoteType !== 'unknown' && doItemNoteType !== 'unknown') {
          return itemNoteType === doItemNoteType
        }
        return false // Ambiguous → don't cross-contaminate rows
      }
      return true // Single SO row → match by code alone
    })
  })
  
  if (strictMatches.length > 0) return strictMatches

  // Step 2: Fallback — Code match across shipments
  const codeMatches = soDetail.value.shipments.filter(shipment => {
    if (!shipment.items || shipment.items.length === 0) return false
    return shipment.items.some(i => i.code === item.code)
  })
  if (codeMatches.length > 0) return codeMatches
  
  // Step 3: Fallback — If Accurate says item is shipped and shipments exist for this SO
  if ((item.qty_shipped || 0) > 0 && soDetail.value.shipments.length > 0) {
    return soDetail.value.shipments
  }
  
  return []
}

// Helper: Get quantity shipped from a specific HDO for this item, respecting note type
const getSingleHdoQty = (hdo, item) => {
  if (!hdo) return 0
  if (!hdo.items || hdo.items.length === 0) {
    return Number(item.qty_shipped || 0)
  }
  const itemNoteType = getNoteType(item.admin_note)
  const sameCodeSoItems = soDetail.value?.items
    ? soDetail.value.items.filter(i => i.code === item.code)
    : []
  const hasMultipleRows = sameCodeSoItems.length > 1
  
  // Find the exact item in the DO matching the note
  let doItem = hdo.items.find(i => {
    if (i.code !== item.code) return false
    if (hasMultipleRows) {
      const doItemNoteType = getNoteType(i.note)
      if (itemNoteType !== 'unknown' && doItemNoteType !== 'unknown') {
        return itemNoteType === doItemNoteType
      }
      return false
    }
    return true
  })
  
  // Fallback if not found by strict note
  if (!doItem) {
    doItem = hdo.items.find(i => i.code === item.code)
  }
  
  return doItem ? Number(doItem.qty_shipped || 0) : Number(item.qty_shipped || 0)
}

const getDisplayedQtyShipped = (item) => {
  let totalHdoQty = 0
  const hdos = getHdosForItem(item)
  hdos.forEach(hdo => {
    totalHdoQty += getSingleHdoQty(hdo, item)
  })
  
  const sameCodeSoItems = soDetail.value?.items ? soDetail.value.items.filter(i => i.code === item.code) : []
  if (sameCodeSoItems.length > 1) {
    return item.qty_shipped || 0
  }
  
  // If no HDO found via note-matching, fall back to Accurate's shipQuantity
  if (hdos.length === 0) {
    return item.qty_shipped || 0
  }
  return Math.max(item.qty_shipped || 0, totalHdoQty)
}

const getDisplayedQtyRemaining = (item) => {
  const shipped = getDisplayedQtyShipped(item)
  return Math.max(0, (item.qty_order || 0) - shipped)
}

const isDisplayedFullyShipped = (item) => {
  return getDisplayedQtyRemaining(item) <= 0
}

const expandedHdoMap = ref({})
const isHdoExpanded = (itemCode) => !!expandedHdoMap.value[itemCode]
const toggleHdoExpanded = (itemCode) => {
  expandedHdoMap.value[itemCode] = !expandedHdoMap.value[itemCode]
}

const getHpoDisplayStatus = (item, hpoShipment) => {
  const baseStatus = getVisualStatus(hpoShipment)
  if (!baseStatus || baseStatus === 'Pending Process') return ''

  return baseStatus === 'Follow up with our forwarder' ? 'Ex-Works' : 
         baseStatus === 'Already in siemens Warehouse' ? 'Tiba Dunex' : 
         baseStatus === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo' : baseStatus
}

const getHpoDisplayDate = (item, hpoShipment) => {
  return getVisualStatusDate(hpoShipment) || '-'
}

const getLogisticsBadgeClass = (statusStr) => {
  const s = String(statusStr || '').toLowerCase()
  if (s.includes('forwarder') || s.includes('exwork') || s.includes('ex-work')) {
    return 'bg-amber-100 dark:bg-amber-950/40 text-amber-800 dark:text-amber-300 border-amber-300 dark:border-amber-800'
  }
  if (s.includes('eta') || s.includes('port')) {
    return 'bg-blue-100 dark:bg-blue-950/40 text-blue-800 dark:text-blue-300 border-blue-300 dark:border-blue-800'
  }
  if (s.includes('dunex') || s.includes('warehouse')) {
    return 'bg-purple-100 dark:bg-purple-950/40 text-purple-800 dark:text-purple-300 border-purple-300 dark:border-purple-800'
  }
  if (s.includes('hokiindo') || s.includes('siap') || s.includes('ready')) {
    return 'bg-emerald-100 dark:bg-emerald-950/40 text-emerald-800 dark:text-emerald-300 border-emerald-300 dark:border-emerald-800'
  }
  return 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border-slate-200 dark:border-slate-700'
}

const getItemPoDiscrepancy = (item) => {
  if (item.qty_to_order <= 0) return null
  if (getDisplayedQtyRemaining(item) <= 0 || isDisplayedFullyShipped(item) || getDisplayedQtyShipped(item) >= (item.qty_order || 0)) return null
  const entries = getHpoEntries(item)
  if (entries.length === 0) return null
  // Only calculate discrepancy if we have verified PO quantities from Accurate
  const accurateEntries = entries.filter(e => e.isFromAccurate)
  if (accurateEntries.length === 0) return null

  const totalPo = accurateEntries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0)
  const diff = totalPo - item.qty_to_order
  if (diff > 0) {
    return {
      type: 'excess',
      text: 'Kelebihan Dipesan di PO Siemens',
      detail: `Barang ini dipesan ${totalPo} ${item.unit} (${diff} ${item.unit} lebih banyak dari kebutuhan pesanan ${item.qty_to_order} ${item.unit}).`
    }
  } else if (diff < 0) {
    const shortage = Math.abs(diff)
    return {
      type: 'shortage',
      text: 'Kekurangan Dipesan di PO Siemens',
      detail: `Barang ini baru dipesan ${totalPo} ${item.unit} (masih kurang ${shortage} ${item.unit} dari kebutuhan pesanan ${item.qty_to_order} ${item.unit}).`
    }
  }
  return null
}

// Helper: Hitung berapa hari sejak tanggal order
const getDaysSinceOrder = () => {
  if (!soDetail.value?.date) return 0
  const orderDate = new Date(soDetail.value.date.split('/').reverse().join('-'))
  const today = new Date()
  const diffTime = today.getTime() - orderDate.getTime()
  return Math.ceil(diffTime / (1000 * 60 * 60 * 24))
}

// Helper: Get HDO number safely considering note type
const getHdoNumber = (item) => {
  const hdos = getHdosForItem(item)
  if (hdos.length > 0) return hdos[0].no
  return item.logistics_hdo
}

// Helper: Get quantity shipped in HDO for specific item
const getHdoQty = (item) => {
  const hdos = getHdosForItem(item)
  if (hdos.length > 0) {
    return getSingleHdoQty(hdos[0], item)
  }
  return item.qty_shipped
}

// Helper: Get all HPO entries for specific item (can have multiple POs with different notes)
const getHpoEntries = (item) => {
  // Jika baris ini murni stok penuh, tidak mungkin ada HPO
  if (getNoteType(item.admin_note) === 'stock' && item.qty_to_order === 0) return []
  
  // 1. If hpoDetails is available (e.g. from manual HPO sync)
  if (hpoDetails.value && hpoDetails.value.length > 0) {
    const poItems = hpoDetails.value.filter(p => 
      p.itemCode === item.code && 
      !isInvalidPo(p.poNumber, p.poStatus) &&
      !isItemHpoUnlinked(item.code, p.poNumber)
    )
    if (poItems.length > 0) {
      return poItems.map(p => ({
        poNumber: p.poNumber,
        poDate: p.poDate,
        quantity: p.quantity,
        description: p.description,
        hsoNumber: p.hsoNumber,
        vendorName: p.vendorName,
        isFromAccurate: true
      }))
    }
  }

  // 2. Direct from item.shipments_data (loaded immediately from Supabase)
  if (item.shipments_data && item.shipments_data.length > 0) {
    const validShips = item.shipments_data.filter(s => 
      s.hpo_number && 
      s.hpo_number.trim() && 
      !isInvalidPo(s.hpo_number) &&
      !isUnlinkedShipment(s)
    )
    if (validShips.length > 0) {
      const shipCount = validShips.length
      return validShips.map(s => ({
        poNumber: s.hpo_number,
        poDate: s.status_date || s.hokiindo_date || s.exwork_date || s.updated_at,
        quantity: shipCount === 1 ? (item.qty_order || item.qty_to_order || 0) : null,
        description: s.admin_notes || '',
        hsoNumber: soDetail.value?.number || '',
        vendorName: s.hpo_number.includes('SIEMENS') ? 'PT. SIEMENS INDONESIA' : '',
        isFromAccurate: false
      }))
    }
  }
  
  return []
}

// Helper: Determine reference type of a HPO entry
const getHpoReferenceType = (hpoEntry, soNumber) => {
  const hsoNum = (hpoEntry.hsoNumber || '').trim().toUpperCase()
  const desc = (hpoEntry.description || '').trim().toUpperCase()
  
  if (hsoNum) {
    if (hsoNum.includes('HSO/')) {
      const currentSoClean = (soNumber || '').replace(/\//g, '').toUpperCase()
      const hsoClean = hsoNum.replace(/\//g, '').toUpperCase()
      if (hsoClean.includes(currentSoClean)) return 'THIS_HSO'
      return 'OTHER_HSO'
    }
    if (hsoNum.includes('HSQ/')) return 'HSQ'
    return 'REF'
  }
  
  if (desc) {
    if (desc.includes('STOCK') || desc.includes('STOK') || desc.includes('PERSEDIAAN')) return 'STOCK'
    if (desc.includes('HSO/')) {
      const currentSoClean = (soNumber || '').replace(/\//g, '').toUpperCase()
      if (desc.includes(currentSoClean)) return 'THIS_HSO'
      return 'OTHER_HSO'
    }
    if (desc.includes('HSQ/')) return 'HSQ'
  }
  
  return 'UNKNOWN'
}

// Helper: Get breakdown of HPO quantities by reference type
const getHpoBreakdown = (item) => {
  const entries = getHpoEntries(item)
  if (entries.length === 0) return null
  
  const totalPo = entries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0)
  const soNumber = soDetail.value?.number || ''
  
  const breakdown = { THIS_HSO: 0, OTHER_HSO: 0, HSQ: 0, STOCK: 0, REF: 0, UNKNOWN: 0 }
  
  entries.forEach(hpo => {
    const type = getHpoReferenceType(hpo, soNumber)
    breakdown[type] = (breakdown[type] || 0) + (hpo.quantity || 0)
  })
  
  return {
    totalPo,
    qtyNeeded: item.qty_to_order,
    excess: totalPo - item.qty_to_order,
    breakdown
  }
}

// Helper: Get specific shipment record for an HPO
const getHpoShipment = (item, hpoNumber) => {
  if (!item.shipments_data || item.shipments_data.length === 0) return {}
  if (!hpoNumber) return item.shipments_data[0] || {}

  const target = String(hpoNumber || '').trim().replace(/HP0/gi, 'HPO').toLowerCase()
  const cleanTarget = target.split(/\s+/)[0]

  const match = item.shipments_data.find(s => {
    if (!s.hpo_number) return false
    const sPo = String(s.hpo_number || '').trim().replace(/HP0/gi, 'HPO').toLowerCase()
    const cleanSPo = sPo.split(/\s+/)[0]
    if (!cleanSPo) return false
    return sPo === target || cleanSPo === cleanTarget || (cleanSPo.length >= 5 && cleanTarget.includes(cleanSPo)) || (cleanTarget.length >= 5 && sPo.includes(cleanTarget)) || isHpoMatch(s.hpo_number, cleanTarget)
  })

  return match || {}
}

const statusPriorityRank = {
  'Already in Hokiindo Raya': 4,
  'Already in siemens Warehouse': 3,
  'ETA Port JKT': 2,
  'Follow up with our forwarder': 1,
  'Pending Process': 0
}

const parseDateSortKey = (dateStr) => {
  if (!dateStr || dateStr === '-' || String(dateStr).toLowerCase().includes('waiting')) return '9999-99-99'
  const dmy = String(dateStr).match(/(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})/)
  if (dmy) return `${dmy[3]}-${dmy[2].padStart(2, '0')}-${dmy[1].padStart(2, '0')}`
  return String(dateStr)
}

const compareForwarderBatches = (batchA, batchB) => {
  const rankA = statusPriorityRank[batchA.rawStatus] || 0
  const rankB = statusPriorityRank[batchB.rawStatus] || 0
  if (rankA !== rankB) return rankB - rankA // Higher rank (closer to arrival) first
  
  const dateA = parseDateSortKey(batchA.rawDate)
  const dateB = parseDateSortKey(batchB.rawDate)
  return dateA.localeCompare(dateB) // Earlier arrival date first
}

// Helper: Get sub-schedules (split deliveries) using Smart FIFO Waterfall Allocation
const getHpoSubSchedules = (item, hpoNumber) => {
  if (!hpoNumber) return []
  const target = String(hpoNumber || '').trim().replace(/HP0/gi, 'HPO').toLowerCase()
  const cleanTarget = target.split(/\s+/)[0]
  if (!cleanTarget) return []

  const currentHso = (soDetail.value?.number || '').trim()

  // 1. Get raw forwarder tracking rows for this specific SKU & HPO
  const matchingRaw = (forwarderTrackingList.value || []).filter(r => {
    return isItemMatch(r.item_code, item.code) && isHpoMatch(r.hpo_number, cleanTarget)
  })

  // Fallback if no raw tracking: check manual shipment
  if (matchingRaw.length === 0) {
    const shipment = getHpoShipment(item, hpoNumber)
    if (shipment && shipment.id && (shipment.exwork_date || shipment.exwork_waiting || shipment.eta_date || shipment.dunex_date || shipment.hokiindo_date || (shipment.current_status && !['Follow up with our forwarder', 'Pending Process'].includes(shipment.current_status)))) {
      const dispStatus = getHpoDisplayStatus(item, shipment)
      const dispDate = getHpoDisplayDate(item, shipment)
      if (dispStatus) {
        return [{
          qty: null,
          status: dispStatus,
          date: dispDate,
          rawStatus: shipment.current_status
        }]
      }
    }
    return []
  }

  // 2. Normalize and consolidate forwarder batches
  const rawBatches = []
  matchingRaw.forEach(r => {
    let status = 'Follow up with our forwarder'
    if (r.status) {
      const sLower = String(r.status).toLowerCase()
      if (sLower.includes('dunex') || sLower.includes('warehouse') || sLower.includes('siemens wh') || sLower.includes('our wh')) {
        status = 'Already in siemens Warehouse'
      } else if (sLower.includes('delivery') || sLower.includes('done') || sLower.includes('delivered') || sLower.includes('customer') || sLower.includes('hokiindo') || r.delivery_date) {
        status = 'Already in Hokiindo Raya'
      } else if (sLower.includes('eta') || sLower.includes('port') || r.eta_date) {
        status = 'ETA Port JKT'
      } else {
        status = 'Follow up with our forwarder'
      }
    } else if (r.delivery_date) {
      status = 'Already in Hokiindo Raya'
    } else if (r.eta_date) {
      status = 'ETA Port JKT'
    } else if (r.exwork_date || r.exwork_waiting) {
      status = 'Follow up with our forwarder'
    }

    const displayStatus = status === 'Follow up with our forwarder' ? 'Ex-Works' 
      : status === 'ETA Port JKT' ? 'ETA JKT' 
      : status === 'Already in siemens Warehouse' ? 'Tiba Dunex' 
      : status === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo' 
      : status

    let displayDate = '-'
    let rawDate = null
    if (status === 'Already in siemens Warehouse') {
      const dDate = r.dunex_date || r.delivery_date || r.eta_date || (r.updated_at ? r.updated_at.split('T')[0] : null)
      if (dDate) { displayDate = formatDateSimple(dDate); rawDate = dDate }
    } else if (r.delivery_date) { 
      displayDate = formatDateSimple(r.delivery_date); rawDate = r.delivery_date 
    } else if (r.eta_date) { 
      displayDate = formatDateSimple(r.eta_date); rawDate = r.eta_date 
    } else if (r.exwork_date) { 
      displayDate = formatDateSimple(r.exwork_date); rawDate = r.exwork_date 
    } else if (r.exwork_waiting) { 
      displayDate = 'Waiting'; rawDate = 'waiting' 
    }

    rawBatches.push({
      status: displayStatus,
      rawStatus: status,
      date: displayDate,
      rawDate: rawDate,
      qty: Number(r.quantity) || 0
    })
  })

  // Group identical status + date batches together
  const groupedBatchesMap = new Map()
  rawBatches.forEach(b => {
    const key = `${b.status}||${b.date}`
    if (!groupedBatchesMap.has(key)) {
      groupedBatchesMap.set(key, { ...b, qty: b.qty })
    } else {
      groupedBatchesMap.get(key).qty += b.qty
    }
  })
  const sortedBatches = Array.from(groupedBatchesMap.values()).sort(compareForwarderBatches)

  // 3. Find all HSO allocations competing for this PO & SKU
  const allPoPool = (allSiblingPoItems.value && allSiblingPoItems.value.length > 0 ? allSiblingPoItems.value : hpoDetails.value) || []
  const competingItems = allPoPool.filter(p => {
    const pPo = String(p.poNumber || p.header?.number || '').trim().replace(/HP0/gi, 'HPO').toLowerCase()
    const pCode = (p.itemCode || p.item_code || '').trim().toUpperCase()
    return isItemMatch(pCode, item.code) && isHpoMatch(pPo, cleanTarget)
  })

  // Group competing allocations by HSO number
  const hsoAllocationsMap = new Map()
  competingItems.forEach(p => {
    const hso = (p.hsoNumber || extractHsoFromNote(p.description || p.detail_notes) || '').trim()
    const hsoKey = hso ? hso : 'OTHER'
    const qty = Number(p.quantity) || 0
    if (!hsoAllocationsMap.has(hsoKey)) {
      hsoAllocationsMap.set(hsoKey, { hsoNumber: hsoKey, qty: qty })
    } else {
      hsoAllocationsMap.get(hsoKey).qty += qty
    }
  })

  // Ensure current HSO is present in the allocation list
  const currentMatchingKey = Array.from(hsoAllocationsMap.keys()).find(k => isHsoNoteMatch(k, currentHso))
  if (!currentMatchingKey) {
    const hpoEntry = getHpoEntries(item).find(e => isHpoMatch(e.poNumber, cleanTarget))
    const needed = hpoEntry?.quantity || item.qty_to_order || item.qty_order || 0
    hsoAllocationsMap.set(currentHso, { hsoNumber: currentHso, qty: needed })
  }

  // Sort competing HSOs in FIFO order (older HSO first)
  const sortedHsoAllocations = Array.from(hsoAllocationsMap.values()).sort((a, b) => compareHsoFifo(a.hsoNumber, b.hsoNumber))

  // 4. Run Smart FIFO Waterfall Allocation
  const batchPool = sortedBatches.map(b => ({ ...b, remainingQty: b.qty }))
  const totalPoolQty = batchPool.reduce((sum, b) => sum + b.remainingQty, 0)
  
  // If forwarder batches have no quantities specified (all 0), return all batches with null qty
  if (totalPoolQty === 0) {
    return sortedBatches.map(b => ({
      qty: null,
      status: b.status,
      date: b.date,
      rawStatus: b.rawStatus
    }))
  }

  // Waterfall through HSOs in FIFO order
  const myAllocations = []
  for (const hsoAlloc of sortedHsoAllocations) {
    let needed = hsoAlloc.qty
    const isTarget = isHsoNoteMatch(hsoAlloc.hsoNumber, currentHso)

    for (const batch of batchPool) {
      if (needed <= 0) break
      if (batch.remainingQty <= 0) continue

      const take = Math.min(needed, batch.remainingQty)
      batch.remainingQty -= take
      needed -= take

      if (isTarget && take > 0) {
        myAllocations.push({
          qty: take,
          status: batch.status,
          date: batch.date,
          rawStatus: batch.rawStatus
        })
      }
    }

    if (isTarget) break
  }

  if (myAllocations.length > 0) {
    return myAllocations
  }

  // Fallback: show the first batch with null qty
  return sortedBatches.slice(0, 1).map(b => ({
    qty: null,
    status: b.status,
    date: b.date,
    rawStatus: b.rawStatus
  }))
}

// Helper: Get non-arrived/pending sub-schedules for an HPO (excluding arrived batches that are represented by HRI)
const getPendingHpoSubSchedules = (item, hpoNumber) => {
  const allSub = getHpoSubSchedules(item, hpoNumber)
  if (!allSub || allSub.length === 0) return []

  const hri = getHriInfo(item, hpoNumber)
  const isArrived = getVisualStatus(getHpoShipment(item, hpoNumber)) === 'Already in Hokiindo Raya'

  // Filter out the 'Already in Hokiindo Raya' / 'Tiba Hokiindo' batches
  const nonArrivedSubs = allSub.filter(s => s.rawStatus !== 'Already in Hokiindo Raya' && s.status !== 'Tiba Hokiindo')

  if (nonArrivedSubs.length > 0) {
    return nonArrivedSubs
  }

  // If all batches are arrived and HRI (or arrived status) is shown below, return empty so it doesn't duplicate
  if (hri || isArrived) {
    return []
  }

  return allSub
}

// Helper: Get Receive Item (HRI) info matching item and HPO strictly for THIS HSO (with Quantity & FIFO allocation)
const getHriInfo = (item, hpoNumber) => {
  const itemCode = (item?.code || item?.item_code || '').trim().toUpperCase()
  const cleanHpo = (hpoNumber || '').trim().toUpperCase().replace(/HP0/gi, 'HPO')
  const currentHso = soDetail.value?.number || ''

  if (!itemCode || !currentHso || !receiveItemDetails.value || receiveItemDetails.value.length === 0) return null

  // 1. Filter HRIs matching this item code and carrying this HSO note
  const hsoMatchingRis = receiveItemDetails.value.filter(ri => {
    const riItemCode = (ri.item_code || '').trim().toUpperCase()
    if (riItemCode !== itemCode) return false
    return isHsoNoteMatch(ri.hso_number, currentHso) || isHsoNoteMatch(ri.detail_notes, currentHso)
  })

  if (hsoMatchingRis.length === 0) return null

  // 2. Direct exact PO match if ri has non-null po_number
  if (cleanHpo) {
    const exactPoMatch = hsoMatchingRis.find(ri => {
      const riPo = (ri.ri?.po_number || '').trim().toUpperCase().replace(/HP0/gi, 'HPO')
      return riPo && (riPo === cleanHpo || riPo.includes(cleanHpo) || cleanHpo.includes(riPo) || isHpoMatch(riPo, cleanHpo))
    })
    if (exactPoMatch?.ri) {
      return {
        id: exactPoMatch.ri.id,
        number: exactPoMatch.ri.number,
        trans_date: exactPoMatch.ri.trans_date,
        quantity: exactPoMatch.quantity,
        unit_name: exactPoMatch.unit_name || item.unit,
        vendor_name: exactPoMatch.ri.vendor_name
      }
    }
  }

  // 3. FIFO Allocation across competing HPOs of this item
  const allHpos = getHpoEntries(item)
  if (allHpos.length === 0) {
    if (hsoMatchingRis.length > 0 && !cleanHpo) {
      const match = hsoMatchingRis[0]
      return {
        id: match.ri?.id,
        number: match.ri?.number,
        trans_date: match.ri?.trans_date,
        quantity: match.quantity,
        unit_name: match.unit_name || item.unit,
        vendor_name: match.ri?.vendor_name
      }
    }
    return null
  }

  // Sort HPOs chronologically (oldest PO first)
  const sortedHpos = [...allHpos].sort((a, b) => {
    const timeA = a.poDate ? new Date(a.poDate).getTime() : 0
    const timeB = b.poDate ? new Date(b.poDate).getTime() : 0
    if (timeA !== timeB) return timeA - timeB
    return (a.poNumber || '').localeCompare(b.poNumber || '')
  })

  // Sort available HRIs chronologically (oldest receipt first)
  const sortedRis = [...hsoMatchingRis].sort((a, b) => {
    const timeA = a.ri?.trans_date ? new Date(a.ri.trans_date).getTime() : 0
    const timeB = b.ri?.trans_date ? new Date(b.ri.trans_date).getTime() : 0
    return timeA - timeB
  })

  // Pool of available HRI receipts
  const riPool = sortedRis.map(r => ({
    id: r.ri?.id,
    number: r.ri?.number,
    trans_date: r.ri?.trans_date,
    vendor_name: r.ri?.vendor_name,
    unit_name: r.unit_name || item.unit,
    qtyRemaining: Number(r.quantity || 0),
    initialQty: Number(r.quantity || 0)
  }))

  let matchedHriForTarget = null

  // Allocate FIFO
  for (const hpo of sortedHpos) {
    let needed = Number(hpo.quantity || item.qty_to_order || 1)
    const isTargetHpo = cleanHpo && (
      hpo.poNumber === cleanHpo ||
      (hpo.poNumber && cleanHpo.includes(hpo.poNumber)) ||
      (cleanHpo && hpo.poNumber.includes(cleanHpo))
    )

    let allocatedQty = 0
    let lastAllocatedRi = null

    for (const ri of riPool) {
      if (ri.qtyRemaining <= 0) continue

      // Date integrity: HRI receipt cannot be earlier than PO creation date
      if (hpo.poDate && ri.trans_date) {
        const poTime = new Date(hpo.poDate).getTime()
        const riTime = new Date(ri.trans_date).getTime()
        // If PO was created > 3 days after HRI, HRI cannot belong to this PO
        if (poTime - riTime > 3 * 24 * 60 * 60 * 1000) {
          continue
        }
      }

      const take = Math.min(needed, ri.qtyRemaining)
      ri.qtyRemaining -= take
      needed -= take
      allocatedQty += take
      lastAllocatedRi = ri

      if (needed <= 0) break
    }

    if (isTargetHpo) {
      if (allocatedQty > 0 && lastAllocatedRi) {
        matchedHriForTarget = {
          id: lastAllocatedRi.id,
          number: lastAllocatedRi.number,
          trans_date: lastAllocatedRi.trans_date,
          quantity: allocatedQty,
          unit_name: lastAllocatedRi.unit_name,
          vendor_name: lastAllocatedRi.vendor_name
        }
      }
      break
    }
  }

  return matchedHriForTarget
}

// Helper: Get comprehensive arrival info for an item across stock, HRI receipts, shipments, and forwarder batches
const getItemArrivalInfo = (item) => {
  const result = {
    isArrived: false,
    isPartial: false,
    arrivedQty: 0,
    neededQty: 0,
    remainingToArrive: 0,
    arrivalDate: null,
    hriList: [],
    arrivedBatches: [],
    pendingBatches: [],
    hpos: []
  }

  if (!item) return result

  // If item is fully shipped to customer via DO, no longer pending arrival
  if (isDisplayedFullyShipped(item)) return result

  const remainingNeeded = getDisplayedQtyRemaining(item)
  const neededQty = item.qty_to_order > 0 ? item.qty_to_order : (remainingNeeded > 0 ? remainingNeeded : (item.qty_order || 0))
  result.neededQty = neededQty

  // 1. PURE STOCK items (barang dari stok internal gudang Hokiindo)
  const isPureStock = item.qty_to_order === 0 || getNoteType(item.admin_note) === 'stock'
  if (isPureStock) {
    result.isArrived = true
    result.isPartial = false
    result.arrivedQty = neededQty
    result.remainingToArrive = 0
    result.arrivalDate = item.hokiindo_date ? formatDateSimple(item.hokiindo_date) : null
    return result
  }

  // 2. CHECK HPOs & SHIPMENTS
  const hpos = getHpoEntries(item)
  result.hpos = hpos

  let totalArrived = 0
  let latestArrivalDate = item.hokiindo_date || null

  if (hpos.length > 0) {
    hpos.forEach(hpo => {
      const hpoNum = hpo.poNumber
      const shipment = getHpoShipment(item, hpoNum)
      const hri = getHriInfo(item, hpoNum)
      const subSchedules = getHpoSubSchedules(item, hpoNum)
      const hpoQty = Number(hpo.quantity) || 0

      let hpoArrivedQty = 0
      let hpoArrivalDate = null

      // Check HRI (Penerimaan barang fisik di gudang Hokiindo via scan/input HRI)
      if (hri) {
        result.hriList.push(hri)
        const qtyFromHri = Number(hri.quantity) || hpoQty || neededQty || 1
        hpoArrivedQty = Math.max(hpoArrivedQty, qtyFromHri)
        hpoArrivalDate = hri.trans_date || hpoArrivalDate
      }

      // Check sub-schedules / forwarder batches
      if (subSchedules && subSchedules.length > 0) {
        subSchedules.forEach(sub => {
          const sText = String(sub.status || '').toLowerCase()
          const rText = String(sub.rawStatus || '').toLowerCase()
          const isBatchArrived = rText.includes('hokiindo') || sText.includes('hokiindo') || (sText.includes('tiba') && !sText.includes('dunex'))
          if (isBatchArrived) {
            result.arrivedBatches.push({ poNumber: hpoNum, ...sub })
            const bQty = Number(sub.qty) || hpoQty || neededQty || 1
            hpoArrivedQty = Math.max(hpoArrivedQty, bQty)
            hpoArrivalDate = sub.date && sub.date !== '-' ? sub.date : hpoArrivalDate
          } else {
            result.pendingBatches.push({ poNumber: hpoNum, ...sub })
          }
        })
      }

      // Check shipment current_status or hokiindo_date
      const isShipmentArrived = getVisualStatus(shipment) === 'Already in Hokiindo Raya' || !!shipment.hokiindo_date
      if (isShipmentArrived) {
        const qtyFromShip = hpoQty || neededQty || 1
        hpoArrivedQty = Math.max(hpoArrivedQty, qtyFromShip)
        hpoArrivalDate = shipment.hokiindo_date || shipment.status_date || hpoArrivalDate
      }

      if (hpoArrivedQty > 0) {
        totalArrived += hpoArrivedQty
        if (hpoArrivalDate) {
          latestArrivalDate = hpoArrivalDate
        }
      }
    })
  }

  // Fallback 1: Item-level status directly from Supabase / webhook
  if (totalArrived === 0) {
    if (item.logistics_status === 'Already in Hokiindo Raya' || item.hokiindo_date) {
      totalArrived = neededQty
      latestArrivalDate = item.hokiindo_date || item.logistics_date || null
    } else {
      // Fallback 2: Check any generic HRI matching item code
      const generalHri = getHriInfo(item, '')
      if (generalHri) {
        result.hriList.push(generalHri)
        totalArrived = Number(generalHri.quantity) || neededQty || 1
        latestArrivalDate = generalHri.trans_date || latestArrivalDate
      }
    }
  }

  result.arrivedQty = totalArrived
  result.arrivalDate = latestArrivalDate ? formatDateSimple(latestArrivalDate) : null

  if (totalArrived > 0) {
    if (neededQty > 0 && totalArrived >= neededQty) {
      result.isArrived = true
      result.isPartial = false
      result.remainingToArrive = 0
    } else if (neededQty > 0 && totalArrived < neededQty) {
      result.isArrived = true
      result.isPartial = true
      result.remainingToArrive = neededQty - totalArrived
    } else {
      result.isArrived = true
      result.isPartial = false
      result.remainingToArrive = 0
    }
  } else {
    result.isArrived = false
    result.isPartial = false
    result.remainingToArrive = neededQty
  }

  return result
}

const isItemArrivedAtHokiindo = (item) => {
  if (isDisplayedFullyShipped(item)) return false
  if (getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) === 0) return false

  const info = getItemArrivalInfo(item)
  return info.isArrived && !info.isPartial
}

const isItemPartiallyArrivedAtHokiindo = (item) => {
  if (isDisplayedFullyShipped(item)) return false
  if (getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) === 0) return false

  const info = getItemArrivalInfo(item)
  return info.isArrived && info.isPartial
}

const getRowStatus = (item) => {
  // PRIORITAS TERTINGGI: Jika item di-hold oleh customer
  if (item.logistics_status === 'Hold by Customer') {
    return { text: 'HOLD BY CUSTOMER', class: 'bg-amber-50 text-amber-700 border-amber-200 dark:bg-amber-900/30 dark:text-amber-400 dark:border-amber-800', icon: Clock }
  }
  
  // Jika fully shipped (semua terkirim dan dikonfirmasi selesai) -> HIJAU
  if (isDisplayedFullyShipped(item)) return { text: 'TERKIRIM', class: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-900/30 dark:text-emerald-400 dark:border-emerald-800', icon: CheckCircle2 }
  
  // Jika sudah dikirim semua (tidak ada sisa tapi belum dikonfirmasi fully_shipped) -> HIJAU
  if (getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) === 0) {
    return { text: 'TERKIRIM', class: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-900/30 dark:text-emerald-400 dark:border-emerald-800', icon: CheckCircle2 }
  }

  // Jika sudah ada pengiriman sebagian ke customer (masih ada sisa) -> DIKIRIM SEBAGIAN
  if (getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) > 0) {
    return { text: `DIKIRIM SEBAGIAN (SISA ${getDisplayedQtyRemaining(item)} ${item.unit})`, class: 'bg-red-50 text-red-700 border-red-200 dark:bg-red-900/30 dark:text-red-400 dark:border-red-800', icon: Truck }
  }

  // Item STOCK (qty_to_order === 0): tidak perlu dipesan, cek status pengiriman saja -> HIJAU
  if (item.qty_to_order === 0 || getNoteType(item.admin_note) === 'stock') {
    return { text: 'SIAP DIKIRIM (STOK)', class: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-900/30 dark:text-emerald-400 dark:border-emerald-800', icon: Package }
  }

  const arrivalInfo = getItemArrivalInfo(item)

  // Jika item sudah tiba PENUH di Gudang Hokiindo -> TIBA DI HOKIINDO (SIAP KIRIM)
  if (arrivalInfo.isArrived && !arrivalInfo.isPartial) {
    return { 
      text: 'TIBA DI HOKIINDO (SIAP KIRIM)', 
      class: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-900/30 dark:text-emerald-400 dark:border-emerald-800', 
      icon: PackageCheck,
      arrivalDate: arrivalInfo.arrivalDate
    }
  }

  // Jika item sudah tiba SEBAGIAN di Gudang Hokiindo -> TIBA SEBAGIAN (SIAP KIRIM SEBAGIAN)
  if (arrivalInfo.isArrived && arrivalInfo.isPartial) {
    return { 
      text: `TIBA SEBAGIAN (SIAP KIRIM ${arrivalInfo.arrivedQty} ${item.unit})`, 
      class: 'bg-teal-50 text-teal-800 border-teal-300 dark:bg-teal-950/40 dark:text-teal-300 dark:border-teal-800', 
      icon: PackageCheck,
      arrivalDate: arrivalInfo.arrivalDate,
      isPartialArrival: true,
      arrivedQty: arrivalInfo.arrivedQty,
      remainingToArrive: arrivalInfo.remainingToArrive
    }
  }

  // Cek HPO aktif dari Accurate PO
  const hpoEntries = getHpoEntries(item)

  // JIKA ITEM PERLU DIPESAN (qty_to_order > 0 / NO STOCK):
  if (item.qty_to_order > 0) {
    if (hpoEntries.length > 0) {
      const totalPo = hpoEntries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0)
      if (totalPo < item.qty_to_order && totalPo > 0) {
        const shortage = item.qty_to_order - totalPo
        const matchedHpb = linkedHpbs.value.find(h => h.itemCode === item.code)
        if (matchedHpb) {
          return { text: `HPB: ${matchedHpb.hpbNumber}`, class: 'bg-indigo-50 text-indigo-700 border-indigo-200 dark:bg-indigo-900/30 dark:text-indigo-400 dark:border-indigo-850', icon: FileText, hpbId: matchedHpb.hpbId }
        }
        if (isInCart(item.code)) {
          return { text: `DI KERANJANG (KURANG ${shortage} ${item.unit})`, class: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-900/30 dark:text-emerald-400 dark:border-emerald-800', icon: ShoppingCart }
        }
        return { text: `KURANG DIPESAN (${shortage} ${item.unit})`, class: 'bg-red-50 text-red-700 border-red-200 dark:bg-red-900/30 dark:text-red-400 dark:border-red-800', icon: AlertTriangle }
      } else if (totalPo > item.qty_to_order) {
        return { text: 'KELEBIHAN DIPESAN', class: 'bg-amber-50 text-amber-700 border-amber-200 dark:bg-amber-900/30 dark:text-amber-400 dark:border-amber-800', icon: AlertTriangle }
      } else {
        // Cek apakah ada status forwarder batch yang sedang transit
        if (arrivalInfo.pendingBatches && arrivalInfo.pendingBatches.length > 0) {
          const topBatch = arrivalInfo.pendingBatches[0]
          return { 
            text: `SUDAH DIPESAN (${topBatch.status})`, 
            class: 'bg-blue-50 text-blue-700 border-blue-200 dark:bg-blue-900/30 dark:text-blue-400 dark:border-blue-800', 
            icon: Truck,
            batchStatus: topBatch.status,
            batchDate: topBatch.date
          }
        }
        return { text: 'SUDAH DIPESAN', class: 'bg-green-50 text-green-700 border-green-200 dark:bg-green-900/30 dark:text-green-400 dark:border-green-800', icon: CheckCircle2 }
      }
    } else {
      // Tidak ada HPO aktif sama sekali (atau HPO telah dihapus dan disync) -> WAJIB PERLU DIPESAN
      const matchedHpb = linkedHpbs.value.find(h => h.itemCode === item.code)
      if (matchedHpb) {
        return { 
          text: `HPB: ${matchedHpb.hpbNumber}`, 
          class: 'bg-indigo-50 text-indigo-700 border-indigo-200 dark:bg-indigo-900/30 dark:text-indigo-400 dark:border-indigo-850', 
          icon: FileText,
          hpbId: matchedHpb.hpbId 
        }
      }
      if (isInCart(item.code)) {
        return { text: `DI KERANJANG (PERLU ${item.qty_to_order} ${item.unit})`, class: 'bg-emerald-50 text-emerald-700 border-emerald-200 dark:bg-emerald-900/30 dark:text-emerald-400 dark:border-emerald-800', icon: ShoppingCart }
      }
      return { text: `PERLU DIPESAN (${item.qty_to_order} ${item.unit})`, class: 'bg-red-50 text-red-700 border-red-200 dark:bg-red-900/30 dark:text-red-400 dark:border-red-800', icon: AlertCircle }
    }
  }

  return { text: 'PENDING', class: 'bg-slate-100 text-slate-700 border-slate-200 dark:bg-slate-800 dark:text-slate-300 dark:border-slate-700', icon: Clock }
}

const hasAnyShipmentStatus = (item, targetStatus) => {
  // If product is already fully shipped to customer, it no longer belongs to in-transit or warehouse arrival tracking filters
  if (isDisplayedFullyShipped(item)) return false
  
  if (targetStatus === 'Already in Hokiindo Raya') {
    return isItemArrivedAtHokiindo(item) || isItemPartiallyArrivedAtHokiindo(item) || item.logistics_status === 'Already in Hokiindo Raya'
  }

  const hpos = getHpoEntries(item)
  if (hpos.length === 0) {
    const hasTracking = !!(
      item.exwork_date ||
      item.exwork_waiting ||
      item.eta_date ||
      item.dunex_date ||
      item.hokiindo_date ||
      (item.logistics_status && item.logistics_status !== 'Pending Process')
    )
    if (!hasTracking) return false

    const status = getVisualStatus({
      current_status: item.logistics_status,
      exwork_date: item.exwork_date,
      exwork_waiting: item.exwork_waiting,
      eta_date: item.eta_date,
      dunex_date: item.dunex_date,
      hokiindo_date: item.hokiindo_date
    })
    return status === targetStatus
  }
  return hpos.some(hpo => {
    const shipment = getHpoShipment(item, hpo.poNumber)
    if (!shipment || Object.keys(shipment).length === 0) return false
    return getVisualStatus(shipment) === targetStatus
  })
}

// Helper: Cek apakah item benar-benar SIAP KIRIM (stok gudang atau barang PO yang sudah tiba di Hokiindo)
const isItemReadyToShip = (item) => {
  if (!item) return false
  if (isDisplayedFullyShipped(item)) return false
  if (getDisplayedQtyRemaining(item) <= 0) return false

  // 1. Barang stok internal gudang Hokiindo (selalu siap kirim jika ada sisa)
  if (item.qty_to_order === 0 || getNoteType(item.admin_note) === 'stock') {
    return true
  }

  // 2. Barang pesanan (PO) yang status logistiknya SUDAH TIBA di Hokiindo (penuh atau sebagian)
  const arrival = getItemArrivalInfo(item)
  if (arrival.isArrived && arrival.arrivedQty > 0) {
    return true
  }

  return false
}

// Computed: Jumlah item yang siap kirim dalam pesanan ini
const readyToShipCount = computed(() => {
  if (!soDetail.value || !soDetail.value.items) return 0
  return soDetail.value.items.filter(i => isItemReadyToShip(i)).length
})

// Helper: Calculate HPO discrepancy
const getHpoShortage = (item) => {
  const entries = getHpoEntries(item)
  if (entries.length === 0) return 0
  
  const totalPo = entries.reduce((sum, hpo) => sum + (hpo.quantity || 0), 0)
  return item.qty_to_order - totalPo
}

// Computed: All unique HPOs associated with this Sales Order
const allLinkedHpos = computed(() => {
  const hpos = new Set()
  
  // 1. From hpoDetails (Accurate PO items matching items of this HSO) - PRIMARY TRUTH
  if (hpoDetails.value && hpoDetails.value.length > 0) {
    hpoDetails.value.forEach(p => {
      if (p.poNumber && p.poNumber.trim() && !isInvalidPo(p.poNumber, p.poStatus)) {
        hpos.add(p.poNumber.trim())
      }
    })
    return Array.from(hpos).filter(Boolean).sort()
  }
  
  // 2. Fallback only while HPO syncing is in progress
  if (isHpoSyncing.value && hpoMapping.value) {
    Object.values(hpoMapping.value).forEach(str => {
      if (str) {
        str.split(',').forEach(n => {
          if (n.trim() && !isInvalidPo(n.trim())) hpos.add(n.trim())
        })
      }
    })
  }
  
  return Array.from(hpos).filter(Boolean).sort()
})

const groupedShipments = computed(() => {
    if (!soDetail.value) return [];
    const shipmentsMap = new Map(); // For DO (HDO)
    const hpoMap = new Map(); // For PO (HPO)
    
    // Create a Set of item codes that belong to this Sales Order
    const validSoItemCodes = new Set(soDetail.value?.items?.map(i => i.code) || []);
    
    // 1. Initialize from Accurate DO history
    if (soDetail.value.shipments) {
        soDetail.value.shipments.forEach(s => {
            const key = s.no.trim().toLowerCase();
            
            // Filter DO items to ONLY include items that belong to this Sales Order
            const filteredAccurateItems = s.items ? s.items.filter(i => validSoItemCodes.has(i.code)) : [];
            
            shipmentsMap.set(key, { 
                no: s.no, 
                type: 'HDO',
                date: s.date, 
                status: s.status, 
                source: s.source || 'ACCURATE', 
                items: filteredAccurateItems
            });
        });
    }

    // 2. Loop through local items to map HDO and HPO
    if (soDetail.value.items) {
        soDetail.value.items.forEach(item => {
            // A. Handle HDO (Pengiriman)
            const hdoRaw = item.logistics_hdo ? item.logistics_hdo.trim() : null;
            if (hdoRaw) {
                const key = hdoRaw.toLowerCase();
                let doc = shipmentsMap.get(key);
                if (!doc) {
                    doc = { no: hdoRaw, type: 'HDO', date: item.logistics_date ? formatDateSimple(item.logistics_date) : '-', status: 'Manual Update', source: 'MANUAL', items: [] };
                    shipmentsMap.set(key, doc);
                }
                // Avoid duplicate if Accurate API already provided this item
                if (!doc.items.some(i => i.code === item.code)) {
                    // if manual, use qty_shipped
                    doc.items.push({ ...item, name: item.name, code: item.code, qty_shipped: item.qty_shipped || 0, unit: item.unit });
                }
            }
            
            // B. Handle HPO (Pesanan Pembelian)
            const hpos = getHpoEntries(item);
            hpos.forEach(hpo => {
                const poNum = (hpo.poNumber || '').trim();
                if (!poNum || isInvalidPo(poNum, hpo.poStatus)) return;
                const key = poNum.toLowerCase();
                let doc = hpoMap.get(key);
                if (!doc) {
                    const shipmentData = getHpoShipment(item, poNum);
                    doc = { 
                        no: poNum, 
                        type: 'HPO', 
                        date: hpo.poDate ? formatDateSimple(hpo.poDate) : ((shipmentData && shipmentData.status_date) ? formatDateSimple(shipmentData.status_date) : '-'), 
                        status: (shipmentData && shipmentData.current_status) ? shipmentData.current_status : 'Diproses', 
                        source: 'DB', 
                        items: [] 
                    };
                    hpoMap.set(key, doc);
                }
                if (!doc.items.some(i => i.code === item.code)) {
                    doc.items.push({ ...item, name: item.name, code: item.code, qty_shipped: hpo.quantity, unit: item.unit });
                }
            });
        });
    }
    
    // Combine HDO and HPO
    const allDocs = [...Array.from(shipmentsMap.values()), ...Array.from(hpoMap.values())];
    
    // Sort by NO descending
    return allDocs.sort((a, b) => b.no.localeCompare(a.no));
})

const openSiePortal = (item) => { const code = item.code ? item.code.trim() : ''; if(!code || code === '-') return; window.open(`https://sieportal.siemens.com/en-id/products-services/detail/${code}?tree=CatalogTree`, '_blank'); }
const toggleSelectAll = () => {
    const activeFilteredCodes = filteredItems.value.filter(i => !isDisplayedFullyShipped(i)).map(i => i.code)
    const allActiveFilteredSelected = activeFilteredCodes.every(code => selectedItemCodes.value.includes(code))
    if (allActiveFilteredSelected) {
        selectedItemCodes.value = selectedItemCodes.value.filter(code => !activeFilteredCodes.includes(code))
    } else {
        const newSelected = new Set([...selectedItemCodes.value, ...activeFilteredCodes])
        selectedItemCodes.value = Array.from(newSelected)
    }
}
const toggleSelection = (code) => { if (selectedItemCodes.value.includes(code)) selectedItemCodes.value = selectedItemCodes.value.filter(id => id !== code); else selectedItemCodes.value.push(code) }

// --- PICKING LIST & RENCANA PENGIRIMAN METHODS ---
const openPickingListModal = () => {
  if (!soDetail.value || !soDetail.value.items) return

  // 1. Jika belum ada barang yang dipilih, otomatis pilih HANYA barang yang SIAP KIRIM (stok atau tiba di Hokiindo)
  if (selectedItemCodes.value.length === 0) {
    const readyItems = soDetail.value.items.filter(i => isItemReadyToShip(i))
    if (readyItems.length === 0) {
      alert("Tidak ada barang yang siap dikirim.\n\nBarang dalam pesanan ini masih berstatus 'Belum Tiba di Hokiindo' (menunggu kedatangan logistik dari supplier/forwarder) dan tidak ada barang dari persediaan/stok.")
      return
    }
    selectedItemCodes.value = readyItems.map(i => i.code)
  } else {
    // 2. Jika user mencentang manual, periksa apakah ada barang yang belum tiba di Hokiindo
    const unreadyItems = soDetail.value.items.filter(i => selectedItemCodes.value.includes(i.code) && !isItemReadyToShip(i))
    if (unreadyItems.length > 0) {
      const codeList = unreadyItems.map(i => i.code).join(', ')
      const confirmInclude = confirm(
        `Perhatian:\nBarang berikut belum tiba di Hokiindo (belum ada data logistik kedatangan):\n${codeList}\n\nApakah Anda tetap ingin memasukkan barang ini ke rencana penyiapan gudang?`
      )
      if (!confirmInclude) {
        selectedItemCodes.value = selectedItemCodes.value.filter(c => !unreadyItems.some(u => u.code === c))
        if (selectedItemCodes.value.length === 0) return
      }
    }
  }

  const selectedItemsData = soDetail.value.items
    .filter(i => selectedItemCodes.value.includes(i.code))
    .map(item => {
      const remaining = getDisplayedQtyRemaining(item)
      const arrivalInfo = getItemArrivalInfo(item)
      const isPartial = arrivalInfo.isArrived && arrivalInfo.isPartial
      const defaultQty = isPartial && arrivalInfo.arrivedQty > 0
        ? Math.min(remaining, arrivalInfo.arrivedQty)
        : (remaining > 0 ? remaining : (item.qty_order || 1))

      return {
        code: item.code,
        name: item.name,
        unit: item.unit || 'Pcs',
        qty_order: item.qty_order || 0,
        qty_shipped: getDisplayedQtyShipped(item),
        qty_remaining: remaining,
        qty_pick: defaultQty,
        admin_note: item.admin_note || '',
        logistics_note: item.logistics_note || '',
        stock_qty: item.parsed_stock_qty || 0,
        status: getRowStatus(item),
        arrivalInfo: arrivalInfo,
        hpoEntries: getHpoEntries(item),
        rawItem: item
      }
    })

  pickingPlan.value = {
    planDate: new Date().toISOString().slice(0, 10),
    notes: '',
    items: selectedItemsData
  }

  isPickingModalOpen.value = true
}

const selectReadyToShipItems = () => {
  const readyItems = (filteredItems.value || []).filter(i => isItemReadyToShip(i))
  if (readyItems.length === 0) {
    alert("Belum ada barang yang siap dikirim.\n\nSemua barang pesanan (PO) dalam tampilan ini belum memiliki status kedatangan (belum tiba di Hokiindo) dan tidak ada barang dari persediaan/stok.")
    return
  }

  const allSelected = readyItems.every(i => selectedItemCodes.value.includes(i.code))
  if (allSelected) {
    selectedItemCodes.value = selectedItemCodes.value.filter(c => !readyItems.some(i => i.code === c))
  } else {
    const newSet = new Set([...selectedItemCodes.value, ...readyItems.map(i => i.code)])
    selectedItemCodes.value = Array.from(newSet)
  }
}

const removePickingItem = (index) => {
  const removed = pickingPlan.value.items.splice(index, 1)[0]
  if (removed) {
    selectedItemCodes.value = selectedItemCodes.value.filter(c => c !== removed.code)
  }
  if (pickingPlan.value.items.length === 0) {
    isPickingModalOpen.value = false
  }
}

const setMaxPickQty = (item) => {
  if (item.arrivalInfo?.isPartial && item.arrivalInfo.arrivedQty > 0) {
    item.qty_pick = Math.min(item.qty_remaining, item.arrivalInfo.arrivedQty)
  } else {
    item.qty_pick = item.qty_remaining > 0 ? item.qty_remaining : (item.qty_order || 1)
  }
}

const printPickingSlip = () => {
  window.print()
}

const copyWaFormat = async () => {
  if (!pickingPlan.value.items || pickingPlan.value.items.length === 0) return

  let text = `*RENCANA PENGIRIMAN BARANG GUDANG*\n`
  text += `📦 *No. HSO*: ${soDetail.value?.number || '-'}\n`
  text += `🏢 *Customer*: ${soDetail.value?.client || '-'}\n`
  text += `📑 *PO Customer*: ${soDetail.value?.po_number || '-'}\n`
  if (soDetail.value?.project && soDetail.value.project !== '-') {
    text += `🏗️ *Proyek*: ${soDetail.value.project}\n`
  }
  text += `📅 *Rencana Kirim*: ${formatDateSimple(pickingPlan.value.planDate)}\n`
  if (pickingPlan.value.notes) {
    text += `📝 *Catatan Gudang*: ${pickingPlan.value.notes}\n`
  }
  text += `\n*DAFTAR BARANG YANG DISIAPKAN:*\n`
  pickingPlan.value.items.forEach((it, idx) => {
    const statusNote = it.status?.text ? ` [${it.status.text}]` : ''
    text += `${idx + 1}. [${it.code}] ${it.name} ➔ *${it.qty_pick} ${it.unit}*${statusNote} (Order: ${it.qty_order}, Sisa: ${it.qty_remaining})\n`
  })
  text += `\n_Catatan: Mohon tim gudang menyiapkan fisik barang sesuai daftar di atas. Surat Jalan resmi akan diterbitkan langsung dari Accurate Online._`

  try {
    await navigator.clipboard.writeText(text)
    isCopiedWaText.value = true
    setTimeout(() => { isCopiedWaText.value = false }, 3000)
  } catch (err) {
    console.warn('Clipboard error:', err)
    alert('Gagal menyalin ke clipboard. Silakan salin teks manual.')
  }
}

const exportPickingExcel = () => {
  if (!pickingPlan.value.items || pickingPlan.value.items.length === 0) return
  const hsoNumber = soDetail.value?.number || '-'

  const metaRows = [
    { "INFORMASI": "DOKUMEN", "DETAIL": "RENCANA PENGIRIMAN & PENYIAPAN BARANG GUDANG" },
    { "INFORMASI": "NO HSO", "DETAIL": hsoNumber },
    { "INFORMASI": "CUSTOMER", "DETAIL": soDetail.value?.client || '-' },
    { "INFORMASI": "PO CUSTOMER", "DETAIL": soDetail.value?.po_number || '-' },
    { "INFORMASI": "TGL RENCANA KIRIM", "DETAIL": formatDateSimple(pickingPlan.value.planDate) },
    { "INFORMASI": "CATATAN GUDANG", "DETAIL": pickingPlan.value.notes || '-' }
  ]

  const itemRows = pickingPlan.value.items.map((it, idx) => ({
    "No": idx + 1,
    "Kode Produk (MLFB)": it.code,
    "Nama / Deskripsi": it.name,
    "Status Logistik": it.status?.text || "-",
    "Qty Order SO": it.qty_order,
    "Qty Terkirim": it.qty_shipped,
    "Qty Sisa SO": it.qty_remaining,
    "Qty Disiapkan": it.qty_pick,
    "Satuan": it.unit,
    "Cek Fisik": "",
    "Catatan": it.admin_note || it.logistics_note || ""
  }))

  const wb = XLSX.utils.book_new()
  const wsMeta = XLSX.utils.json_to_sheet(metaRows)
  const wsItems = XLSX.utils.json_to_sheet(itemRows)

  wsItems['!cols'] = [
    { wch: 6 },
    { wch: 22 },
    { wch: 45 },
    { wch: 14 },
    { wch: 14 },
    { wch: 14 },
    { wch: 16 },
    { wch: 10 },
    { wch: 14 },
    { wch: 30 }
  ]

  XLSX.utils.book_append_sheet(wb, wsItems, "Barang Disiapkan")
  XLSX.utils.book_append_sheet(wb, wsMeta, "Info Rencana")

  const safeNo = hsoNumber.replace(/[\/\\?%*:|"<>]/g, '_')
  XLSX.writeFile(wb, `RENCANA_PENGIRIMAN_${safeNo}_${pickingPlan.value.planDate}.xlsx`)
}

const savePickingPlan = () => {
  isSavingPickingPlan.value = true
  try {
    const planKey = `hso_picking_${soDetail.value?.number || resolvedSoId.value}`
    const dataToSave = {
      soNumber: soDetail.value?.number,
      savedAt: new Date().toISOString(),
      planDate: pickingPlan.value.planDate,
      notes: pickingPlan.value.notes,
      items: pickingPlan.value.items.map(i => ({
        code: i.code,
        name: i.name,
        qty_pick: i.qty_pick,
        unit: i.unit
      }))
    }
    localStorage.setItem(planKey, JSON.stringify(dataToSave))
    alert(`Rencana Pengiriman berhasil disimpan!\n\n${pickingPlan.value.items.length} item siap disiapkan oleh tim gudang. Surat Jalan resmi akan diterbitkan langsung dari Accurate Online.`)
  } catch (err) {
    console.warn('Save picking plan error:', err)
    alert('Gagal menyimpan rencana pengiriman: ' + err.message)
  } finally {
    isSavingPickingPlan.value = false
  }
}
const openActionModal = (item) => { 
  isBulkMode.value = false
  selectedItem.value = item
  selectedItemCodes.value = []
  
  console.log('📝 Opening modal for item:', item.code)
  
  const validStatuses = statusOptions.map(o => o.value)
  const hpos = getHpoEntries(item)
  const hpoStatuses = {}
  
  if (hpos.length === 0) {
    // Default (No HPO)
    const existingStatus = item.logistics_status || 'Follow up with our forwarder'
    hpoStatuses['default'] = {
      status: validStatuses.includes(existingStatus) ? existingStatus : 'Follow up with our forwarder',
      exwork_date: item.exwork_date || '',
      eta_date: item.eta_date || '',
      dunex_date: item.dunex_date || '',
      hokiindo_date: item.hokiindo_date || '',
      ready_date: item.ready_date || '',
      admin_notes: item.logistics_note || '',
      _hasShipmentRow: !!item.logistics_id,
      _originalStatus: existingStatus
    }
  } else {
    hpos.forEach(hpo => {
      const ship = getHpoShipment(item, hpo.poNumber)
      // Use getVisualStatus to get the true displayed status (respects date fields)
      const visualStatus = getVisualStatus(ship)
      const existingStatus = validStatuses.includes(visualStatus) ? visualStatus : 'Follow up with our forwarder'
      hpoStatuses[hpo.poNumber] = {
        status: existingStatus,
        exwork_date: ship.exwork_date || '',
        eta_date: ship.eta_date || '',
        dunex_date: ship.dunex_date || '',
        hokiindo_date: ship.hokiindo_date || '',
        ready_date: ship.ready_date || '',
        admin_notes: (ship && ship.id) ? (ship.admin_notes || '') : (item.logistics_note || ''),
        _hasShipmentRow: !!(ship && ship.id), // Track whether a DB row exists
        _originalStatus: existingStatus       // Track original to detect changes
      }
    })
  }
  
  formStatus.value = { 
    hpoStatuses,
    notes: '' 
  }
  
  console.log('📋 Form populated:', formStatus.value)
  isModalOpen.value = true 
}
const openBulkEditModal = () => { if (selectedItemCodes.value.length === 0) return; isBulkMode.value = true; selectedItem.value = soDetail.value.items.find(i => i.code === selectedItemCodes.value[0]); formStatus.value = { hpoStatuses: { 'default': { status: 'Follow up with our forwarder', exwork_date: '', eta_date: '', dunex_date: '', hokiindo_date: '', admin_notes: '' } }, notes: '' }; isModalOpen.value = true }

const saveUpdate = async () => { 
    isSubmitting.value = true
    const targetItems = isBulkMode.value ? soDetail.value.items.filter(i => selectedItemCodes.value.includes(i.code)) : [selectedItem.value]
    
    try { 
        for (const item of targetItems) { 
            // Loop through all hpoStatuses in formStatus
            const hpoKeys = Object.keys(formStatus.value.hpoStatuses)
            
            for (const key of hpoKeys) {
                const statusData = formStatus.value.hpoStatuses[key]
                const isHoldByCustomer = statusData.admin_notes && statusData.admin_notes.includes('Hold by Customer')
                const finalStatus = isHoldByCustomer ? 'Hold by Customer' : statusData.status
                
                // If the key is 'default', the HPO is null, otherwise it is the key itself
                const refNumber = key === 'default' ? null : key
                
                const shipmentPayload = { 
                    hpo_number: refNumber, 
                    current_status: finalStatus, 
                    exwork_date: statusData.exwork_date || null,
                    eta_date: statusData.eta_date || null,
                    dunex_date: statusData.dunex_date || null,
                    hokiindo_date: statusData.hokiindo_date || null,
                    updated_at: new Date(), 
                    item_code: item.code, 
                    item_seq: item.seq,
                    admin_notes: statusData.admin_notes 
                }
                
                console.log('📦 Shipment payload:', shipmentPayload)
                
                // Get logistics_id for THIS hpo
                let shipmentId = null
                if (item.shipments_data) {
                    const targetRef = String(refNumber || '').trim().replace(/HP0/gi, 'HPO').toLowerCase()
                    const existingShipment = item.shipments_data.find(s => {
                        if (refNumber === null && !s.hpo_number) return true
                        const sPo = String(s.hpo_number || '').trim().replace(/HP0/gi, 'HPO').toLowerCase()
                        return sPo === targetRef
                    })
                    if (existingShipment) shipmentId = existingShipment.id
                } else if (!refNumber) {
                    shipmentId = item.logistics_id
                }
                


                
                if (!shipmentId) { 
                    const { data: newShip, error: errNew } = await supabase.from('shipments').insert({ so_id: String(soDetail.value.id), shipment_type: 'IMPORT_PO', ...shipmentPayload }).select().single()
                    if (errNew) throw errNew
                    shipmentId = newShip.id 
                } else { 
                    const { error: errUpd } = await supabase.from('shipments').update(shipmentPayload).eq('id', shipmentId)
                    if (errUpd) throw errUpd 
                } 

                // Optimistic local state updates for immediate UI responsiveness
                if (statusData.admin_notes !== undefined) {
                    item.logistics_note = statusData.admin_notes
                    if (selectedItem.value && selectedItem.value.code === item.code) {
                        selectedItem.value.logistics_note = statusData.admin_notes
                    }
                }
                item.logistics_status = finalStatus
                if (item.shipments_data) {
                    const shipObj = item.shipments_data.find(s => s.id === shipmentId || (refNumber ? s.hpo_number === refNumber : !s.hpo_number))
                    if (shipObj) {
                        Object.assign(shipObj, shipmentPayload, { id: shipmentId })
                    } else {
                        item.shipments_data.push({ id: shipmentId, so_id: String(soDetail.value.id), ...shipmentPayload })
                    }
                }
                const localListIdx = (shipmentList.value || []).findIndex(s => s.id === shipmentId)
                if (localListIdx !== -1) {
                    Object.assign(shipmentList.value[localListIdx], shipmentPayload, { id: shipmentId })
                } else {
                    shipmentList.value.push({ id: shipmentId, so_id: String(soDetail.value.id), ...shipmentPayload })
                } 
                
                let eventDate = null
                if (finalStatus === 'Follow up with our forwarder') eventDate = statusData.exwork_date
                else if (finalStatus === 'ETA Port JKT') eventDate = statusData.eta_date
                else if (finalStatus === 'Already in siemens Warehouse') eventDate = statusData.dunex_date
                else if (finalStatus === 'Already in Hokiindo Raya') eventDate = statusData.hokiindo_date
                else if (finalStatus === 'Hold by Customer') eventDate = new Date().toISOString().split('T')[0] 
                
                const userEmail = currentUser.value?.email || 'Unknown User'
                const itemName = item.name || item.code
                await supabase.from('shipment_logs').insert({ 
                  shipment_id: shipmentId, 
                  status_name: finalStatus, 
                  event_date: eventDate, 
                  notes: formStatus.value.notes || (isBulkMode.value ? 'Bulk Update' : ''),
                  user_email: userEmail,
                  action_detail: `Update item "${itemName}" (HPO: ${refNumber || 'N/A'}) ke status "${finalStatus}"`
                }) 
            }
        } 
        
        await fetchDetail(true, false) // skip HPO sync, no loading screen
        isModalOpen.value = false
        selectedItemCodes.value = [] 
    } catch (error) { alert("Gagal update status: " + error.message) } finally { isSubmitting.value = false } 
}

const unlinkHpo = async (item, poNumber) => {
  if (!item || !poNumber) return
  const itemLabel = item.name || item.code
  if (!confirm(`Lepas kaitan PO "${poNumber}" dari item "${itemLabel}"?\n\nPO ini tidak akan lagi dihubungkan ke pesanan ini.`)) return

  try {
    isSubmitting.value = true
    const soIdStr = String(resolvedSoId.value || soDetail.value?.id)
    const adminNote = `[UNLINKED] Dilepas oleh ${currentUser.value?.email || 'User'} pada ${new Date().toLocaleString('id-ID')}`
    
    // Find existing shipment row
    const existingShip = (shipmentList.value || []).find(s => s.item_code === item.code && s.hpo_number === poNumber)
    let shipmentId = existingShip?.id

    if (shipmentId) {
      const { error } = await supabase
        .from('shipments')
        .update({
          admin_notes: adminNote,
          updated_at: new Date()
        })
        .eq('id', shipmentId)
      if (error) throw error
    } else {
      const { data: newShip, error } = await supabase
        .from('shipments')
        .insert({
          so_id: soIdStr,
          item_code: item.code,
          item_seq: item.seq,
          hpo_number: poNumber,
          shipment_type: 'IMPORT_PO',
          current_status: 'Follow up with our forwarder',
          admin_notes: adminNote,
          status_date: new Date().toISOString().split('T')[0]
        })
        .select()
        .single()
      if (error) throw error
      shipmentId = newShip?.id
    }

    if (shipmentId) {
      try {
        await supabase.from('shipment_logs').insert({
          shipment_id: shipmentId,
          status_name: 'UNLINKED',
          event_date: new Date().toISOString().split('T')[0],
          notes: `Dilepas kaitan dari ${soDetail.value?.number || soIdStr}`,
          user_email: currentUser.value?.email || 'User',
          action_detail: `Lepas kaitan PO "${poNumber}" dari item "${item.code}"`
        })
      } catch (e) {
        console.warn('Log error:', e)
      }
    }

    // Update local shipmentList in place
    const targetIdx = (shipmentList.value || []).findIndex(s => s.item_code === item.code && s.hpo_number === poNumber)
    if (targetIdx !== -1) {
      shipmentList.value[targetIdx].admin_notes = adminNote
    } else {
      shipmentList.value.push({
        id: shipmentId,
        so_id: soIdStr,
        item_code: item.code,
        hpo_number: poNumber,
        current_status: 'Follow up with our forwarder',
        admin_notes: adminNote
      })
    }

    // Update item.shipments_data
    if (item.shipments_data) {
      item.shipments_data = item.shipments_data.filter(s => s.hpo_number !== poNumber)
    }

    // Update hpoDetails
    if (hpoDetails.value) {
      hpoDetails.value = hpoDetails.value.filter(p => !(p.itemCode === item.code && p.poNumber === poNumber))
    }

    // Update hpoMapping
    if (hpoMapping.value && hpoMapping.value[item.code]) {
      const remainHpos = hpoMapping.value[item.code]
        .split(',')
        .map(s => s.trim())
        .filter(s => s && s !== poNumber && !isItemHpoUnlinked(item.code, s))
      hpoMapping.value[item.code] = remainHpos.join(', ')
    }

    // If modal is open and has this HPO key, remove it
    if (formStatus.value?.hpoStatuses && formStatus.value.hpoStatuses[poNumber]) {
      delete formStatus.value.hpoStatuses[poNumber]
      if (Object.keys(formStatus.value.hpoStatuses).length === 0) {
        formStatus.value.hpoStatuses = {
          default: {
            status: 'Follow up with our forwarder',
            exwork_date: '',
            eta_date: '',
            dunex_date: '',
            hokiindo_date: '',
            admin_notes: ''
          }
        }
      }
    }

    alert(`Kaitan PO "${poNumber}" berhasil dilepas dari item ini.`)
  } catch (err) {
    console.error('Error unlinking PO:', err)
    alert(`Gagal melepas kaitan PO: ${err.message || err}`)
  } finally {
    isSubmitting.value = false
  }
}

const shareToClient = async () => { let codeToUse = uniqueTrackingCode.value; if (!codeToUse) { const newUniqueCode = generateUUID(); const { data, error } = await supabase.from('so_tracking_links').insert({ so_id: String(resolvedSoId.value), unique_code: newUniqueCode }).select('unique_code').single(); if (error) { alert('Gagal generate link'); return } codeToUse = data.unique_code; uniqueTrackingCode.value = codeToUse; } const trackingUrl = `${window.location.origin}/public/tracking/${codeToUse}`; navigator.clipboard.writeText(trackingUrl).then(() => { isLinkCopied.value = true; setTimeout(() => isLinkCopied.value = false, 3000); }) }

// --- HSO EMAIL REMINDER SYSTEM ---
const isEmailModalOpen = ref(false)
const isSendingEmail = ref(false)
const isSiemensCopied = ref(false)
const isResumeCopied = ref(false)
const emailForm = ref({
  to: 'info@hokiindo.co.id, sales@hokiindo.co.id',
  subject: '',
  customMessage: ''
})

const openEmailModal = () => {
  if (!soDetail.value) return
  emailForm.value.subject = `[Reminder HSO] Resume Logistik ${soDetail.value.number} - ${soDetail.value.client}`
  emailForm.value.customMessage = `Berikut resume status pengiriman produk untuk Sales Order ${soDetail.value.number} (${soDetail.value.client}):`
  isEmailModalOpen.value = true
}

const undeliveredItems = computed(() => {
  if (!soDetail.value || !soDetail.value.items) return []
  return soDetail.value.items
    .filter(item => !isDisplayedFullyShipped(item))
    .map(item => {
      const rowStatus = getRowStatus(item)
      return {
        code: item.code,
        name: item.name,
        qty_order: item.quantity || item.qty_order || 0,
        qty_shipped: getDisplayedQtyShipped(item),
        qty_remaining: getDisplayedQtyRemaining(item),
        statusText: rowStatus.text,
        statusClass: rowStatus.class
      }
    })
})

const siemensPushItems = computed(() => {
  if (!soDetail.value || !soDetail.value.items) return []
  const list = []
  
  soDetail.value.items.forEach(item => {
    const noteType = getNoteType(item.admin_note)
    const isNoStock = noteType === 'no_stock' || item.qty_to_order > 0
    if (!isNoStock) return

    const hpos = getHpoEntries(item)
        .sort((a, b) => {
          const typeA = getHpoReferenceType(a, soDetail.value?.number || '')
          const typeB = getHpoReferenceType(b, soDetail.value?.number || '')
          if (typeA === 'THIS_HSO' && typeB !== 'THIS_HSO') return -1
          if (typeA !== 'THIS_HSO' && typeB === 'THIS_HSO') return 1
          return 0
        })
    let remainingToPush = item.qty_to_order

    hpos.forEach(hpo => {
      const shipment = getHpoShipment(item, hpo.poNumber)
      const visualStatus = getVisualStatus(shipment)
      
      // Status must NOT be "Already in Hokiindo Raya"
      if (visualStatus !== 'Already in Hokiindo Raya') {
        const pushQty = Math.min(hpo.quantity, remainingToPush)
        if (pushQty > 0) {
          list.push({
            code: item.code,
            name: item.name,
            hpo: hpo.poNumber,
            qty: pushQty,
            status: visualStatus === 'Follow up with our forwarder' ? 'Ex-Works' : visualStatus === 'ETA Port JKT' ? 'ETA JKT' : visualStatus === 'Already in siemens Warehouse' ? 'Tiba Dunex' : visualStatus,
            date: getVisualStatusDate(shipment)
          })
          remainingToPush -= pushQty
        }
      }
    })
  })
  
  return list
})

const copyTableToClipboard = async (tableType) => {
  let htmlContent = ''
  
  if (tableType === 'siemens') {
    if (siemensPushItems.value.length === 0) return
    
    htmlContent = `
      <table style="width: 100%; border-collapse: collapse; font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; color: #334155;">
        <thead>
          <tr style="background-color: #f8fafc; border-bottom: 2px solid #fee2e2;">
            <th style="text-align: left; padding: 10px; font-weight: 700; color: #475569;">Kode Produk</th>
            <th style="text-align: left; padding: 10px; font-weight: 700; color: #475569;">Nama Produk</th>
            <th style="text-align: left; padding: 10px; font-weight: 700; color: #475569;">HPO</th>
            <th style="text-align: center; padding: 10px; font-weight: 700; color: #475569; width: 60px;">Qty</th>
            <th style="text-align: left; padding: 10px; font-weight: 700; color: #475569;">Status</th>
          </tr>
        </thead>
        <tbody>
    `
    siemensPushItems.value.forEach(item => {
      htmlContent += `
        <tr style="border-bottom: 1px solid #fee2e2;">
          <td style="padding: 10px; font-family: 'Plus Jakarta Sans', sans-serif; font-weight: bold; color: #0f172a;">${item.code}</td>
          <td style="padding: 10px; color: #334155;">${item.name}</td>
          <td style="padding: 10px; font-family: 'Plus Jakarta Sans', sans-serif; color: #475569;">${item.hpo}</td>
          <td style="padding: 10px; text-align: center; font-weight: bold; color: #0f172a;">${item.qty}</td>
          <td style="padding: 10px; color: #dc2626; font-weight: bold;">${item.status} (${item.date || '-'})</td>
        </tr>
      `
    })
    htmlContent += `
        </tbody>
      </table>
    `
  } else if (tableType === 'resume') {
    if (undeliveredItems.value.length === 0) return
    
    htmlContent = `
      <table style="width: 100%; border-collapse: collapse; font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; color: #334155;">
        <thead>
          <tr style="background-color: #f8fafc; border-bottom: 2px solid #fee2e2;">
            <th style="text-align: left; padding: 10px; font-weight: 700; color: #475569;">Kode Produk</th>
            <th style="text-align: left; padding: 10px; font-weight: 700; color: #475569;">Nama Produk</th>
            <th style="text-align: center; padding: 10px; font-weight: 700; color: #475569; width: 60px;">Order</th>
            <th style="text-align: center; padding: 10px; font-weight: 700; color: #475569; width: 60px;">Kirim</th>
            <th style="text-align: center; padding: 10px; font-weight: 700; color: #475569; width: 60px;">Sisa</th>
          </tr>
        </thead>
        <tbody>
    `
    undeliveredItems.value.forEach(item => {
      htmlContent += `
        <tr style="border-bottom: 1px solid #fee2e2;">
          <td style="padding: 10px; font-family: 'Plus Jakarta Sans', sans-serif; font-weight: bold; color: #0f172a;">${item.code}</td>
          <td style="padding: 10px; color: #334155;">${item.name}</td>
          <td style="padding: 10px; text-align: center; color: #334155;">${item.qty_order}</td>
          <td style="padding: 10px; text-align: center; color: #2563eb; font-weight: bold;">${item.qty_shipped}</td>
          <td style="padding: 10px; text-align: center; color: #dc2626; font-weight: bold;">${item.qty_remaining}</td>
        </tr>
      `
    })
    htmlContent += `
        </tbody>
      </table>
    `
  }

  try {
    const type = 'text/html'
    const blob = new Blob([htmlContent], { type })
    const data = [new ClipboardItem({ [type]: blob })]
    await navigator.clipboard.write(data)
    
    if (tableType === 'siemens') {
      isSiemensCopied.value = true
      setTimeout(() => isSiemensCopied.value = false, 2000)
    } else {
      isResumeCopied.value = true
      setTimeout(() => isResumeCopied.value = false, 2000)
    }
  } catch (err) {
    console.error('Failed to copy table:', err)
    alert('Gagal menyalin tabel.')
  }
}

const generateEmailHtml = () => {
  const number = soDetail.value.number
  const client = soDetail.value.client
  const customMsg = emailForm.value.customMessage || ''
  
  let html = `
  <html>
  <head>
    <style>
      body { font-family: 'Plus Jakarta Sans', sans-serif; line-height: 1.6; color: #334155; margin: 0; padding: 20px; background-color: #f8fafc; }
      .container { max-width: 750px; margin: 0 auto; background: #ffffff; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05), 0 2px 4px -1px rgba(0,0,0,0.03); border: 1px solid #e2e8f0; }
      .header { background: linear-gradient(135deg, #dc2626 0%, #991b1b 100%); color: #ffffff; padding: 25px; text-align: center; }
      .header h1 { margin: 0; font-size: 20px; font-weight: 800; letter-spacing: -0.5px; }
      .header p { margin: 5px 0 0 0; opacity: 0.8; font-size: 13px; }
      .content { padding: 25px; }
      .custom-msg { font-size: 13.5px; color: #1e293b; margin-bottom: 20px; white-space: pre-line; background-color: #f1f5f9; padding: 12px 16px; border-left: 4px solid #dc2626; border-radius: 4px; }
      .section-title { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; margin: 25px 0 10px 0; padding-bottom: 6px; border-bottom: 2px solid #fee2e2; }
      .section-title.push { color: #dc2626; border-color: #fee2e2; }
      .section-title.resume { color: #dc2626; border-color: #fee2e2; }
      
      table { width: 100%; border-collapse: collapse; margin-bottom: 20px; font-size: 12px; }
      th { background-color: #f8fafc; color: #475569; font-weight: 700; text-align: left; padding: 8px 10px; border-bottom: 1px solid #e2e8f0; }
      td { padding: 8px 10px; border-bottom: 1px solid #f1f5f9; vertical-align: top; }
      
      .badge { display: inline-block; padding: 2px 6px; border-radius: 4px; font-size: 9px; font-weight: 700; text-transform: uppercase; }
      .badge.push { background-color: #fef2f2; color: #991b1b; border: 1px solid #fee2e2; }
      .badge.info { background-color: #eff6ff; color: #1e40af; border: 1px solid #dbeafe; }
      
      .footer { background-color: #f8fafc; padding: 15px; text-align: center; font-size: 10px; color: #64748b; border-top: 1px solid #e2e8f0; }
    </style>
  </head>
  <body>
    <div class="container">
      <div class="header">
        <h1>RESUME LOGISTIK SALES ORDER</h1>
        <p>${number} &bull; ${client}</p>
      </div>
      <div class="content">
        <div class="custom-msg">${customMsg}</div>
  `

  if (siemensPushItems.value.length > 0) {
    html += `
        <div class="section-title push">🚨 KELOMPOK PUSH SIEMENS (NO STOCK + HPO AKTIF)</div>
        <table>
          <thead>
            <tr>
              <th style="width: 25%;">Kode Produk</th>
              <th style="width: 35%;">Nama Produk</th>
              <th style="width: 15%;">HPO</th>
              <th style="text-align: center; width: 8%;">Qty</th>
              <th style="width: 17%;">Status</th>
            </tr>
          </thead>
          <tbody>
    `
    siemensPushItems.value.forEach(item => {
      html += `
            <tr>
              <td style="font-family: 'Plus Jakarta Sans', sans-serif; font-weight: bold;">${item.code}</td>
              <td>${item.name}</td>
              <td style="font-family: 'Plus Jakarta Sans', sans-serif;">${item.hpo}</td>
              <td style="text-align: center; font-weight: bold;">${item.qty}</td>
              <td><span class="badge push">${item.status} (${item.date || '-'})</span></td>
            </tr>
      `
    })
    html += `
          </tbody>
        </table>
    `
  }

  if (undeliveredItems.value.length > 0) {
    html += `
        <div class="section-title resume">📋 RESUME PRODUK SO (BELUM DIKIRIM PENUH)</div>
        <table>
          <thead>
            <tr>
              <th style="width: 25%;">Kode Produk</th>
              <th style="width: 45%;">Nama Produk</th>
              <th style="text-align: center; width: 10%;">Order</th>
              <th style="text-align: center; width: 10%;">Kirim</th>
              <th style="text-align: center; width: 10%;">Sisa</th>
            </tr>
          </thead>
          <tbody>
    `
    undeliveredItems.value.forEach(item => {
      html += `
            <tr>
              <td style="font-family: 'Plus Jakarta Sans', sans-serif; font-weight: bold;">${item.code}</td>
              <td>${item.name}</td>
              <td style="text-align: center;">${item.qty_order}</td>
              <td style="text-align: center; color: #2563eb; font-weight: bold;">${item.qty_shipped}</td>
              <td style="text-align: center; color: #dc2626; font-weight: bold;">${item.qty_remaining}</td>
            </tr>
      `
    })
    html += `
          </tbody>
        </table>
    `
  }

  html += `
      </div>
      <div class="footer">
        <p>Email ini dikirimkan via sistem <strong>HSO Logistics Tracker</strong> Hokiindo Raya.</p>
        <p>&copy; ${new Date().getFullYear()} PT Hokiindo Raya. All rights reserved.</p>
      </div>
    </div>
  </body>
  </html>
  `
  return html
}

const sendReminderEmail = async () => {
  if (isSendingEmail.value) return
  isSendingEmail.value = true
  
  try {
    const htmlBody = generateEmailHtml()
    
    const { data, error } = await supabase.functions.invoke('send-custom-email', {
      body: {
        to: emailForm.value.to,
        subject: emailForm.value.subject,
        html: htmlBody
      }
    })
    
    if (error) throw error
    if (data && data.error) throw new Error(data.error)
    
    alert('Email reminder berhasil terkirim!')
    isEmailModalOpen.value = false
  } catch (err) {
    console.error('[SendEmail] Error:', err)
    alert('Gagal mengirim email: ' + err.message)
  } finally {
    isSendingEmail.value = false
  }
}

const downloadingAttId = ref(null)

const formatFileSize = (bytes) => {
  if (!bytes) return ''
  if (typeof bytes === 'string' && (bytes.includes('KB') || bytes.includes('MB') || bytes.includes('B'))) return bytes
  const num = Number(bytes)
  if (isNaN(num)) return bytes
  if (num >= 1024 * 1024) return (num / (1024 * 1024)).toFixed(1) + ' MB'
  return (num / 1024).toFixed(0) + ' KB'
}

// --- UNIVERSAL ATTACHMENT PREVIEW STATE & ACTIONS ---
const previewModalOpen = ref(false)
const previewDoc = ref(null)
const previewDocUrl = ref('')
const previewTextContent = ref('')
const previewCsvHeaders = ref([])
const previewCsvRows = ref([])
const csvViewMode = ref('table') // 'table' | 'raw'
const csvSearchQuery = ref('')
const isTextCopied = ref(false)
const isLoadingPreview = ref(false)
const previewAttKey = ref(null)

const getFileExt = (doc) => {
  if (!doc) return ''
  const name = (doc.fileName || doc.name || doc.title || '').toLowerCase()
  const ext = (doc.extension || doc.fileExtension || '').toLowerCase().replace(/^\./, '')
  if (ext && ext !== 'file') return ext
  const parts = name.split('.')
  return parts.length > 1 ? parts.pop() : ''
}

const getFileCategory = (doc) => {
  const ext = getFileExt(doc)
  if (['pdf'].includes(ext)) return 'pdf'
  if (['jpg', 'jpeg', 'png', 'webp', 'gif', 'svg', 'bmp', 'ico', 'tiff', 'jfif', 'avif'].includes(ext)) return 'image'
  if (['txt', 'csv', 'json', 'log', 'xml', 'md', 'html', 'css', 'js', 'ts', 'sql', 'yaml', 'yml', 'env', 'sh'].includes(ext)) return 'text'
  if (['doc', 'docx', 'xls', 'xlsx', 'ppt', 'pptx', 'rtf'].includes(ext)) return 'office'
  if (['mp4', 'webm', 'ogg', 'mov', 'm4v', 'avi', 'mkv'].includes(ext)) return 'video'
  if (['mp3', 'wav', 'ogg', 'm4a', 'aac', 'flac', 'wma'].includes(ext)) return 'audio'
  return 'other'
}

const isPdfDoc = (doc) => getFileCategory(doc) === 'pdf'
const isImageDoc = (doc) => getFileCategory(doc) === 'image'
const isTextDoc = (doc) => getFileCategory(doc) === 'text'
const isOfficeDoc = (doc) => getFileCategory(doc) === 'office'
const isVideoDoc = (doc) => getFileCategory(doc) === 'video'
const isAudioDoc = (doc) => getFileCategory(doc) === 'audio'

const getMimeType = (ext) => {
  const map = {
    pdf: 'application/pdf',
    jpg: 'image/jpeg',
    jpeg: 'image/jpeg',
    png: 'image/png',
    webp: 'image/webp',
    gif: 'image/gif',
    svg: 'image/svg+xml',
    bmp: 'image/bmp',
    txt: 'text/plain',
    csv: 'text/csv',
    json: 'application/json',
    html: 'text/html',
    xml: 'text/xml',
    doc: 'application/msword',
    docx: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
    xls: 'application/vnd.ms-excel',
    xlsx: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
    ppt: 'application/vnd.ms-powerpoint',
    pptx: 'application/vnd.openxmlformats-officedocument.presentationml.presentation',
    mp4: 'video/mp4',
    webm: 'video/webm',
    mov: 'video/quicktime',
    mp3: 'audio/mpeg',
    wav: 'audio/wav',
  }
  return map[ext] || 'application/octet-stream'
}

// Simple CSV parser for in-app table preview
const parseCsv = (text) => {
  if (!text) return { headers: [], rows: [] }
  const lines = text.split(/\r?\n/).filter(line => line.trim().length > 0)
  if (lines.length === 0) return { headers: [], rows: [] }
  
  const parseLine = (line) => {
    const result = []
    let cur = ''
    let inQuotes = false
    for (let i = 0; i < line.length; i++) {
      const char = line[i]
      if (char === '"') {
        if (inQuotes && line[i + 1] === '"') {
          cur += '"'
          i++
        } else {
          inQuotes = !inQuotes
        }
      } else if ((char === ',' || char === ';') && !inQuotes) {
        result.push(cur.trim())
        cur = ''
      } else {
        cur += char
      }
    }
    result.push(cur.trim())
    return result
  }

  const headers = parseLine(lines[0])
  const rows = lines.slice(1).map(parseLine)
  return { headers, rows }
}

const filteredCsvRows = computed(() => {
  if (!csvSearchQuery.value || !csvSearchQuery.value.trim()) return previewCsvRows.value
  const q = csvSearchQuery.value.toLowerCase().trim()
  return previewCsvRows.value.filter(row => row.some(cell => String(cell).toLowerCase().includes(q)))
})

const copyPreviewText = () => {
  if (!previewTextContent.value) return
  navigator.clipboard.writeText(previewTextContent.value)
  isTextCopied.value = true
  setTimeout(() => { isTextCopied.value = false }, 2500)
}

const openAttachmentPreview = async (att) => {
  if (!att) return
  const attKey = att.id || att.attachmentId || att.name || att.fileName
  previewAttKey.value = attKey
  isLoadingPreview.value = true
  previewDoc.value = att
  previewTextContent.value = ''
  previewCsvHeaders.value = []
  previewCsvRows.value = []
  csvSearchQuery.value = ''
  csvViewMode.value = 'table'

  try {
    const fileName = att.fileName || att.name || att.title || 'dokumen_transaksi'
    const ext = getFileExt(att)
    const category = getFileCategory(att)

    const { data, error } = await supabase.functions.invoke('accurate-print-doc', {
      body: {
        attachmentId: att.id || att.attachmentId,
        url: att.tempPath || att.url || att.downloadUrl || att.path,
        filename: fileName,
        returnBase64: true
      }
    })
    if (error) throw error
    if (!data) throw new Error('File tidak ditemukan dari Accurate')

    if (previewDocUrl.value && previewDocUrl.value.startsWith('blob:')) {
      window.URL.revokeObjectURL(previewDocUrl.value)
    }

    if (data.base64) {
      const byteCharacters = atob(data.base64)
      const byteNumbers = new Uint8Array(byteCharacters.length)
      for (let i = 0; i < byteCharacters.length; i++) {
        byteNumbers[i] = byteCharacters.charCodeAt(i)
      }

      if (category === 'image') {
        // Direct base64 dataUrl for images guarantees 100% crisp render with zero blob issues
        previewDocUrl.value = data.dataUrl || `data:${data.contentType || 'image/jpeg'};base64,${data.base64}`
      } else if (category === 'pdf') {
        const blob = new Blob([byteNumbers], { type: 'application/pdf' })
        previewDocUrl.value = window.URL.createObjectURL(blob)
      } else if (category === 'text') {
        const decodedText = new TextDecoder('utf-8').decode(byteNumbers)
        previewTextContent.value = decodedText
        if (ext === 'csv') {
          const { headers, rows } = parseCsv(decodedText)
          previewCsvHeaders.value = headers
          previewCsvRows.value = rows
        }
        const blob = new Blob([byteNumbers], { type: data.contentType || 'text/plain' })
        previewDocUrl.value = window.URL.createObjectURL(blob)
      } else {
        const blob = new Blob([byteNumbers], { type: data.contentType || 'application/octet-stream' })
        previewDocUrl.value = window.URL.createObjectURL(blob)
      }
    } else if (data.dataUrl) {
      previewDocUrl.value = data.dataUrl
    } else {
      throw new Error('Data dokumen tidak valid')
    }

    previewModalOpen.value = true
  } catch (err) {
    console.error('Preview attachment error:', err)
    alert('Gagal memuat preview dokumen: ' + (err.message || 'Error'))
  } finally {
    isLoadingPreview.value = false
    previewAttKey.value = null
  }
}

const openInNewTab = () => {
  if (!previewDocUrl.value) return

  // Modern browsers block direct navigation to data: URLs in top frames.
  // Convert data: URL to a Blob URL so the browser opens it natively in the new tab.
  if (previewDocUrl.value.startsWith('data:')) {
    try {
      const parts = previewDocUrl.value.split(',')
      const mimeMatch = parts[0].match(/:(.*?);/)
      const mime = mimeMatch ? mimeMatch[1] : 'image/jpeg'
      const bstr = atob(parts[1])
      let n = bstr.length
      const u8arr = new Uint8Array(n)
      while (n--) {
        u8arr[n] = bstr.charCodeAt(n)
      }
      const blob = new Blob([u8arr], { type: mime })
      const blobUrl = window.URL.createObjectURL(blob)
      window.open(blobUrl, '_blank')
      return
    } catch (e) {
      console.warn('Fallback opening tab from data URL:', e)
    }
  }

  window.open(previewDocUrl.value, '_blank')
}

const closeAttachmentPreview = () => {
  previewModalOpen.value = false
  if (previewDocUrl.value && previewDocUrl.value.startsWith('blob:')) {
    window.URL.revokeObjectURL(previewDocUrl.value)
  }
  previewDocUrl.value = ''
  previewTextContent.value = ''
  previewCsvHeaders.value = []
  previewCsvRows.value = []
  previewDoc.value = null
}

const downloadAttachment = async (att) => {
  if (!att) return
  const attKey = att.id || att.attachmentId || att.name || att.fileName
  downloadingAttId.value = attKey
  try {
    const fileName = att.fileName || att.name || att.title || 'dokumen_transaksi'
    const { data, error } = await supabase.functions.invoke('accurate-print-doc', {
      body: {
        attachmentId: att.id || att.attachmentId,
        url: att.tempPath || att.url || att.downloadUrl || att.path,
        filename: fileName,
        returnBase64: true
      }
    })
    if (error) throw error
    if (!data || !data.base64) throw new Error('File tidak ditemukan')

    const byteCharacters = atob(data.base64)
    const byteNumbers = new Uint8Array(byteCharacters.length)
    for (let i = 0; i < byteCharacters.length; i++) {
      byteNumbers[i] = byteCharacters.charCodeAt(i)
    }
    const blob = new Blob([byteNumbers], { type: data.contentType || 'application/octet-stream' })
    const url = window.URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = fileName
    document.body.appendChild(a)
    a.click()
    window.URL.revokeObjectURL(url)
    a.remove()
  } catch (err) {
    console.error('Download attachment error:', err)
    if (att.url || att.downloadUrl) {
      window.open(att.url || att.downloadUrl, '_blank')
    } else {
      alert('Gagal mengunduh dokumen transaksi: ' + (err.message || 'Error'))
    }
  } finally {
    downloadingAttId.value = null
  }
}
</script>

<template>
  <div class="min-h-screen bg-gray-50/50 dark:bg-[#0f172a] pb-20 font-sans transition-colors duration-300">
    <div class="w-full mx-auto pt-6 space-y-5">

      <!-- ERROR STATE -->
      <div v-if="errorMessage" class="flex flex-col items-center justify-center p-12 text-center bg-white dark:bg-slate-800 rounded-xl border border-amber-100 dark:border-amber-900 shadow-sm animate-in zoom-in-95 duration-300">
        <div class="bg-amber-50 dark:bg-amber-950/20 p-4 rounded-full mb-6">
            <AlertTriangle class="w-12 h-12 text-amber-500" />
        </div>
        <h3 class="text-xl font-bold text-slate-800 dark:text-slate-200 mb-2">Gagal Menghubungkan ke Accurate</h3>
        <p class="text-sm text-slate-500 dark:text-slate-400 mb-4 max-w-md mx-auto">
          Koneksi Accurate sedang sibuk atau sesi Anda perlu disegarkan. Jangan panik, data Anda aman. Silakan klik tombol <strong>Coba Lagi</strong> di bawah.
        </p>
        <p class="text-[11px] text-slate-400 dark:text-slate-500 font-mono mb-8 max-w-sm mx-auto bg-slate-50 dark:bg-slate-900 px-3 py-1.5 rounded-lg border border-slate-100 dark:border-slate-800 break-all">
          Detail Error: {{ errorMessage }}
        </p>
        <div class="flex gap-4">
            <Button @click="handleBack()" variant="outline" class="font-bold text-xs uppercase tracking-wider rounded-xl">Kembali ke List</Button>
            <Button @click="fetchDetail(false, true)" variant="default" class="bg-red-650 hover:bg-red-550 text-white font-bold text-xs uppercase tracking-wider rounded-xl bg-red-600 hover:bg-red-500">Coba Lagi</Button>
        </div>
      </div>

      <div v-else-if="isLoading" class="flex flex-col items-center justify-center h-[60vh]">
        <div class="w-80 max-w-full">
          <div class="flex justify-between items-center mb-2">
            <p class="text-gray-600 dark:text-gray-400 font-medium text-sm">{{ loadingMessage }}</p>
            <span class="text-red-600 font-bold text-sm">{{ loadingProgress }}%</span>
          </div>
          <div class="w-full bg-gray-200 dark:bg-slate-700 rounded-full h-3 overflow-hidden">
            <div class="bg-red-600 h-3 rounded-full transition-all duration-300 ease-out" :style="{ width: loadingProgress + '%' }"></div>
          </div>
        </div>
      </div>

      <div v-else-if="soDetail" class="space-y-5 font-sans">

        <!-- DEGRADED ACCURATE NOTICE BANNER -->
        <div v-if="isAccurateDegraded" class="p-4 bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800/60 rounded-xl flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 text-amber-900 dark:text-amber-200 shadow-sm animate-in fade-in duration-300">
          <div class="flex items-start sm:items-center gap-3">
            <div class="p-2 bg-amber-100 dark:bg-amber-900/50 rounded-lg text-amber-700 dark:text-amber-400 shrink-0">
              <AlertTriangle class="w-5 h-5" />
            </div>
            <div class="text-xs space-y-0.5">
              <div class="font-bold text-amber-900 dark:text-amber-100 flex items-center gap-1.5">
                <span>Mode Siaga (Server Detail Accurate Sedang Lambat / Timeout)</span>
                <span class="px-1.5 py-0.5 text-[10px] font-semibold bg-amber-200 dark:bg-amber-800 text-amber-900 dark:text-amber-100 rounded">Ringkasan Aktif</span>
              </div>
              <p class="text-amber-800/90 dark:text-amber-300/90">
                Server detail Accurate Online sedang antre atau lambat merespons (&gt; 20s). Data transaksi resmi (Customer: <strong>{{ soDetail.client }}</strong>, PO: <strong>{{ soDetail.po_number }}</strong>, Nilai: <strong>{{ formatRupiah(soDetail.total_amount) }}</strong>, Status: <strong>{{ soDetail.status_global }}</strong>) berhasil dimuat.
              </p>
            </div>
          </div>
          <button 
            @click="fetchDetail(false, true)" 
            class="px-3.5 py-2 text-xs font-semibold bg-amber-600 hover:bg-amber-700 text-white rounded-lg transition-colors shrink-0 cursor-pointer flex items-center gap-1.5 shadow-xs whitespace-nowrap"
          >
            <RefreshCw class="w-3.5 h-3.5" />
            <span>Muat Ulang Detail</span>
          </button>
        </div>

        <!-- TOP BAR: BREADCRUMB & COMPACT ACTIONS -->
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div class="flex items-center gap-2 text-xs">
            <button 
              @click="handleBack()" 
              class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-semibold border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors shadow-2xs cursor-pointer"
            >
              <ArrowLeft class="w-3.5 h-3.5"/>
              <span>Kembali</span>
            </button>
            <span class="text-slate-300 dark:text-slate-700">/</span>
            <span class="font-medium text-slate-500 dark:text-slate-400 cursor-pointer hover:underline" @click="handleBack()">Sales Orders</span>
            <span class="text-slate-300 dark:text-slate-700">/</span>
            <span class="font-bold text-slate-900 dark:text-slate-100 font-sans">{{ soDetail.number }}</span>
          </div>

          <!-- ACTION BUTTONS -->
          <div class="flex flex-wrap items-center gap-2">
            <!-- Tombol Rencana Pengiriman (Penyiapan Gudang) -->
            <Button 
              size="sm" 
              class="h-8 px-3 text-xs font-semibold text-white bg-blue-600 hover:bg-blue-700 dark:bg-blue-600 dark:hover:bg-blue-500 transition-all cursor-pointer shadow-xs flex items-center gap-1.5" 
              @click="openPickingListModal"
              title="Buat rencana penyiapan barang gudang sebelum surat jalan resmi diterbitkan dari Accurate"
            >
              <ClipboardCheck class="w-3.5 h-3.5"/>
              <span>{{ selectedItemCodes.length > 0 ? `Rencana Kirim (${selectedItemCodes.length})` : 'Rencana Pengiriman' }}</span>
            </Button>

            <Button v-if="selectedItemCodes.length > 0 && canWrite" size="sm" class="h-8 px-3 text-xs bg-slate-900 text-white hover:bg-slate-800 dark:bg-white dark:text-slate-900 dark:hover:bg-slate-200 transition-all font-semibold cursor-pointer" @click="openBulkEditModal">
              <Layers class="w-3.5 h-3.5 mr-1.5"/> Update ({{ selectedItemCodes.length }})
            </Button>

            <Button v-if="canWrite" size="sm" variant="outline" class="h-8 px-3 text-xs font-semibold border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 transition-all cursor-pointer" @click="syncFromLogisticsDb" :disabled="isExcelParsing || isLoading">
              <RefreshCw class="w-4 h-4 mr-1.5 text-indigo-600 dark:text-indigo-400 shrink-0" :class="isExcelParsing ? 'animate-spin' : ''"/>
              <span>{{ isExcelParsing ? 'Syncing...' : 'Sync Logistik' }}</span>
            </Button>

            <Button 
              v-if="soDetail?.number && soDetail.number.toUpperCase().startsWith('HSB')"
              size="sm" 
              class="h-8 px-3 text-xs font-bold text-white bg-amber-600 hover:bg-amber-700 transition-all cursor-pointer shadow-xs" 
              @click="router.push('/hsb-to-hso')"
            >
              <ArrowRightLeft class="w-3.5 h-3.5 mr-1.5"/>
              <span>Konversi ke HSO</span>
            </Button>

            <DropdownMenu>
              <DropdownMenuTrigger as-child>
                <Button size="sm" variant="outline" class="h-8 px-3 text-xs font-semibold border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 transition-all cursor-pointer" :disabled="isLoading">
                  <FileSpreadsheet class="w-3.5 h-3.5 mr-1.5 text-emerald-600 dark:text-emerald-400"/>
                  <span>Export Excel</span>
                  <ChevronDown class="w-3 h-3 ml-1 opacity-60" />
                </Button>
              </DropdownMenuTrigger>
              <DropdownMenuContent align="end" class="dark:bg-slate-900 dark:border-slate-800 rounded-xl w-60 p-1 shadow-lg border border-slate-200 font-sans">
                <DropdownMenuItem @click="exportReminderExcel" class="dark:hover:bg-slate-800 rounded-lg cursor-pointer py-2 px-2.5 flex items-center gap-2">
                  <Bell class="w-4 h-4 text-emerald-600 dark:text-emerald-400 shrink-0" />
                  <span class="font-medium text-xs text-slate-800 dark:text-slate-200">Export Reminder PO</span>
                </DropdownMenuItem>
                <DropdownMenuItem @click="exportAllHpoExcel" class="dark:hover:bg-slate-800 rounded-lg cursor-pointer py-2 px-2.5 flex items-center gap-2">
                  <FileSpreadsheet class="w-4 h-4 text-teal-600 dark:text-teal-400 shrink-0" />
                  <span class="font-medium text-xs text-slate-800 dark:text-slate-200">Export Semua HPO</span>
                </DropdownMenuItem>
                <DropdownMenuItem @click="exportFullHsoExcel" class="dark:hover:bg-slate-800 rounded-lg cursor-pointer py-2 px-2.5 flex items-center gap-2">
                  <Download class="w-4 h-4 text-red-600 dark:text-red-400 shrink-0" />
                  <span class="font-medium text-xs text-slate-800 dark:text-slate-200">Export Detail HSO (Lengkap)</span>
                </DropdownMenuItem>
              </DropdownMenuContent>
            </DropdownMenu>

            <Button v-if="canWrite" size="sm" variant="outline" class="h-8 px-3 text-xs font-semibold border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 transition-all cursor-pointer" @click="openEmailModal" :disabled="isLoading">
              <Mail class="w-3.5 h-3.5 mr-1.5 text-red-600 dark:text-red-400"/>
              <span>Email Reminder</span>
            </Button>

            <Button v-if="canWrite" size="sm" class="h-8 px-3 text-xs font-semibold text-white bg-red-600 hover:bg-red-700 dark:bg-red-600 dark:hover:bg-red-500 transition-all cursor-pointer" @click="shareToClient" :disabled="isLinkCopied || isLoading">
              <component :is="isLinkCopied ? CheckCircle2 : Share2" class="w-3.5 h-3.5 mr-1.5"/>
              <span>{{ isLinkCopied ? 'Link Disalin!' : 'Share Link' }}</span>
            </Button>
          </div>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-xl shadow-2xs font-sans divide-y divide-slate-200/80 dark:divide-slate-800 overflow-hidden">
          <!-- HEADER DATA SECTION -->
          <div class="p-5">
            <div class="flex flex-col">
              <h1 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white tracking-tight font-sans">
                {{ soDetail.number }}
              </h1>
              <span v-if="soDetail.po_number && soDetail.po_number !== '-'" class="text-xs font-medium text-slate-500 dark:text-slate-400 mt-1.5">
                PO Customer: {{ soDetail.po_number }}
              </span>


              <p class="text-sm font-medium text-slate-500 dark:text-slate-400 mt-1.5 font-sans">
                {{ soDetail.client }}
              </p>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-1.5 font-sans" v-if="soDetail.project && soDetail.project !== '-'">
                <span class="text-slate-400 font-normal">Proyek:</span>
                <span class="font-medium ml-1">{{ soDetail.project }}</span>
              </p>
              <p class="text-xs text-slate-400 dark:text-slate-500 mt-2 font-sans inline-flex items-center gap-1.5">
                <Calendar class="w-3.5 h-3.5"/>
                <span>{{ soDetail.date }}</span>
              </p>
            </div>
          </div>

          <!-- COMPACT STATS SUMMARY -->
          <div class="grid grid-cols-1 sm:grid-cols-3 sm:divide-x divide-slate-200/80 dark:divide-slate-800">
            <div class="p-4 sm:pr-4">
              <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Total Nilai</p>
              <p class="text-xl font-bold text-slate-900 dark:text-white mt-0.5">{{ formatCurrency(soDetail.total_amount) }}</p>
            </div>
            <div class="p-4 sm:px-4 border-t sm:border-t-0 border-slate-200/80 dark:border-slate-800">
              <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Total Item</p>
              <p class="text-xl font-bold text-slate-900 dark:text-white mt-0.5">{{ soDetail.items.length }} <span class="text-xs font-normal text-slate-500">Produk</span></p>
            </div>
            <div class="p-4 sm:pl-4 space-y-1.5 border-t sm:border-t-0 border-slate-200/80 dark:border-slate-800">
              <div class="flex items-center justify-between">
                <p class="text-xs font-medium text-slate-400 uppercase tracking-wider">Progress Pengiriman</p>
                <span class="text-xs font-bold text-red-600 dark:text-red-400">{{ fulfillmentPercentage(soDetail.items) }}%</span>
              </div>
              <Progress :model-value="fulfillmentPercentage(soDetail.items)" class="h-2 bg-slate-100 dark:bg-slate-800" indicator-class="bg-red-600 dark:bg-red-500" />
            </div>
          </div>
        </div>

        <!-- DOKUMEN TRANSAKSI ACCURATE CARD -->
        <div class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-xl shadow-2xs p-4 font-sans space-y-3">
          <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-2.5">
            <div class="flex items-center gap-2">
              <Paperclip class="w-4 h-4 text-red-600 dark:text-red-400" />
              <h3 class="text-sm font-bold text-slate-900 dark:text-white">Dokumen Transaksi</h3>
              <span v-if="soDetail.attachments && soDetail.attachments.length > 0" class="text-[11px] font-semibold bg-red-50 dark:bg-red-950/40 text-red-600 dark:text-red-400 px-2 py-0.5 rounded-full border border-red-200 dark:border-red-800">
                {{ soDetail.attachments.length }} Dokumen
              </span>
            </div>
            <span class="text-[11px] font-medium text-slate-400 dark:text-slate-500">Accurate Online</span>
          </div>

          <!-- Attachments List -->
          <div v-if="soDetail.attachments && soDetail.attachments.length > 0" class="divide-y divide-slate-100 dark:divide-slate-800">
            <div 
              v-for="(att, idx) in soDetail.attachments" 
              :key="att.id || idx" 
              class="py-2.5 flex items-center justify-between gap-3 hover:bg-slate-50/80 dark:hover:bg-slate-800/50 px-2.5 rounded-lg transition-colors group cursor-pointer"
              @click="openAttachmentPreview(att)"
            >
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-8 h-8 rounded-lg bg-red-50 dark:bg-red-950/30 border border-red-100 dark:border-red-900/50 flex items-center justify-center shrink-0 group-hover:bg-red-100 dark:group-hover:bg-red-900/50 transition-colors">
                  <FileText v-if="isPdfDoc(att)" class="w-4 h-4 text-red-500" />
                  <FileSpreadsheet v-else-if="getFileExt(att) === 'csv' || getFileExt(att) === 'xlsx' || getFileExt(att) === 'xls'" class="w-4 h-4 text-emerald-600 dark:text-emerald-400" />
                  <FileText v-else-if="isOfficeDoc(att)" class="w-4 h-4 text-blue-600 dark:text-blue-400" />
                  <FileCode v-else-if="isTextDoc(att)" class="w-4 h-4 text-indigo-500" />
                  <Film v-else-if="isVideoDoc(att)" class="w-4 h-4 text-purple-500" />
                  <Music v-else-if="isAudioDoc(att)" class="w-4 h-4 text-amber-500" />
                  <Paperclip v-else class="w-4 h-4 text-red-500" />
                </div>
                <div class="min-w-0">
                  <p class="text-xs font-semibold text-slate-800 dark:text-slate-200 group-hover:text-red-600 dark:group-hover:text-red-400 transition-colors truncate">
                    {{ att.fileName || att.name || att.title || `Dokumen ${idx + 1}` }}
                  </p>
                  <p class="text-[11px] text-slate-400 dark:text-slate-500 flex items-center gap-2 mt-0.5">
                    <span v-if="att.timeView || att.uploadDate || att.date || att.createdDate">{{ att.timeView || att.uploadDate || att.date || att.createdDate }}</span>
                    <span v-if="(att.timeView || att.uploadDate || att.date) && (att.filesizeInMega || att.fileSize || att.size || att.filesize)">&bull;</span>
                    <span>{{ att.filesizeInMega || formatFileSize(att.fileSize || att.size || att.filesize) }} {{ att.fileExtension || att.fileType || '' }}</span>
                  </p>
                </div>
              </div>

              <div class="flex items-center gap-1 shrink-0" @click.stop>
                <Button 
                  size="sm" 
                  variant="outline" 
                  class="h-8 px-2.5 text-xs font-semibold text-slate-700 dark:text-slate-200 hover:text-red-600 hover:bg-red-50 dark:hover:bg-red-950/40 border-slate-200 dark:border-slate-700 rounded-lg cursor-pointer flex items-center gap-1.5 shadow-2xs" 
                  @click="openAttachmentPreview(att)" 
                  :disabled="isLoadingPreview && previewAttKey === (att.id || att.attachmentId || att.name)"
                  title="Lihat / Preview Dokumen"
                >
                  <Loader2 v-if="isLoadingPreview && previewAttKey === (att.id || att.attachmentId || att.name)" class="w-3.5 h-3.5 animate-spin text-red-600" />
                  <Eye v-else class="w-3.5 h-3.5 text-red-600 dark:text-red-400" />
                  <span class="text-[11px]">Lihat</span>
                </Button>

                <Button 
                  size="sm" 
                  variant="ghost" 
                  class="h-8 w-8 p-0 text-slate-500 hover:text-slate-800 dark:text-slate-400 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800 rounded-lg cursor-pointer" 
                  @click="downloadAttachment(att)" 
                  :disabled="downloadingAttId === (att.id || att.attachmentId || att.name)"
                  title="Download File"
                >
                  <Loader2 v-if="downloadingAttId === (att.id || att.attachmentId || att.name)" class="w-3.5 h-3.5 animate-spin text-slate-600" />
                  <Download v-else class="w-3.5 h-3.5" />
                </Button>
              </div>
            </div>
          </div>

          <!-- Empty State -->
          <div v-else class="text-xs text-slate-400 dark:text-slate-500 italic flex items-center gap-2 py-3 px-2 bg-slate-50/50 dark:bg-slate-900/50 rounded-lg border border-dashed border-slate-200 dark:border-slate-800">
            <Info class="w-4 h-4 text-slate-400 shrink-0" />
            <span>Belum ada dokumen transaksi yang diunggah di Accurate Online untuk pesanan ini.</span>
          </div>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-xl shadow-2xs overflow-visible flex flex-col font-sans">
          <div class="sticky top-[57px] z-30 border-b border-slate-200 dark:border-slate-800 px-4 py-3 bg-white dark:bg-slate-900 shrink-0 rounded-t-xl shadow-xs">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex items-center gap-2">
                <span class="text-sm font-bold text-slate-900 dark:text-white">Detail Produk &amp; Logistik</span>
                <span class="text-xs font-medium text-slate-500 dark:text-slate-400 bg-slate-100 dark:bg-slate-800 px-2 py-0.5 rounded-md border border-slate-200/60 dark:border-slate-700/60">
                  {{ filteredItems.length }} / {{ soDetail?.items?.length || 0 }} Produk
                </span>
              </div>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5 w-full sm:w-auto">
                <button 
                  @click="selectReadyToShipItems" 
                  class="h-8 px-2.5 text-xs font-semibold rounded-lg border border-blue-200 dark:border-blue-800/80 bg-blue-50 dark:bg-blue-950/40 text-blue-700 dark:text-blue-300 hover:bg-blue-100 dark:hover:bg-blue-900/50 flex items-center justify-center gap-1.5 transition-colors cursor-pointer shrink-0"
                  :title="readyToShipCount > 0 ? `Centang otomatis ${readyToShipCount} barang siap kirim (stok atau tiba di Hokiindo)` : 'Belum ada barang yang siap kirim (belum tiba di Hokiindo)'"
                >
                  <PackageCheck class="w-3.5 h-3.5 text-blue-600 dark:text-blue-400" />
                  <span>Pilih Siap Kirim</span>
                  <span v-if="readyToShipCount > 0" class="px-1.5 py-0.2 rounded-full bg-blue-600 text-white text-[10px] font-bold">
                    {{ readyToShipCount }}
                  </span>
                </button>
                <div class="relative w-full sm:w-60">
                  <Search class="absolute left-3 top-1/2 -translate-y-1/2 h-3.5 w-3.5 text-slate-400" />
                  <input 
                    v-model="itemSearchQuery" 
                    type="text" 
                    placeholder="Cari SKU / nama..." 
                    class="pl-8 pr-3 py-1.5 h-8 w-full text-xs border border-slate-200 dark:border-slate-700 rounded-lg bg-white dark:bg-slate-800 text-slate-900 dark:text-slate-100 focus:outline-none focus:ring-1 focus:ring-red-500 font-sans" 
                  />
                </div>
                <div class="w-full sm:w-44">
                  <select 
                    v-model="itemStatusFilter"
                    class="px-2.5 py-1.5 h-8 w-full text-xs border border-slate-200 dark:border-slate-700 rounded-lg bg-white dark:bg-slate-800 text-slate-900 dark:text-slate-100 focus:outline-none focus:ring-1 focus:ring-red-500 font-sans cursor-pointer"
                  >
                    <option value="ALL">Semua Status</option>
                    <option value="NEED_ORDER">Perlu / Kurang PO</option>
                    <option value="ORDERED">Sudah PO</option>
                    <option value="IN_TRANSIT">Proses Forwarder / Dunex</option>
                    <option value="READY">Siap Kirim (Stok / Hokiindo)</option>
                    <option value="PARTIAL">Dikirim Sebagian</option>
                    <option value="SHIPPED">Terkirim</option>
                    <option value="HOLD">Hold by Customer</option>
                  </select>
                </div>
              </div>
            </div>
            <!-- Mobile Select All Checkbox -->
            <div class="flex items-center gap-2.5 sm:hidden mt-3 pt-3 border-t border-slate-100 dark:border-slate-800/80">
              <input type="checkbox" id="mobile-select-all" class="w-4.5 h-4.5 rounded border-slate-300 text-red-600 focus:ring-red-500 cursor-pointer" :checked="isAllSelected" @change="toggleSelectAll"/>
              <label for="mobile-select-all" class="text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider cursor-pointer">Pilih Semua Produk</label>
            </div>
          </div>
          <!-- Desktop/Tablet View (Table Layout) -->
          <div class="hidden md:block w-full overflow-visible flex-1">
            <div class="w-full">
              <Table wrapperClass="overflow-visible" class="w-full text-xs">
                <TableHeader class="bg-slate-50 dark:bg-slate-900 sticky top-[113px] z-20 shadow-xs border-b border-slate-200/80 dark:border-slate-800">
                  <TableRow class="hover:bg-transparent border-none">
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 w-10 text-center py-2.5 px-1.5 border-b border-slate-200/80 dark:border-slate-800">
                     <div class="flex items-center justify-center">
                        <input type="checkbox" class="w-4 h-4 rounded accent-red-600 cursor-pointer" :checked="isAllSelected" @change="toggleSelectAll"/>
                     </div>
                  </TableHead>
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider py-2.5 px-2.5 border-b border-slate-200/80 dark:border-slate-800">Nama Produk</TableHead>
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 text-center text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider w-16 py-2.5 px-1 border-b border-slate-200/80 dark:border-slate-800">Order</TableHead>
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 text-center text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider w-16 py-2.5 px-1 border-b border-slate-200/80 dark:border-slate-800">Stok</TableHead>
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 text-center text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider w-16 py-2.5 px-1 border-b border-slate-200/80 dark:border-slate-800">Terkirim</TableHead>
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 text-center text-xs font-bold text-red-600 dark:text-red-400 uppercase tracking-wider w-16 py-2.5 px-1 border-b border-slate-200/80 dark:border-slate-800">Sisa</TableHead>
                  
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 pl-2 text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider w-56 lg:w-64 py-2.5 px-2 border-b border-slate-200/80 dark:border-slate-800">Status</TableHead>
                  <TableHead class="sticky top-[113px] z-20 bg-slate-50 dark:bg-slate-900 text-right pr-3 text-xs font-bold text-slate-500 dark:text-slate-400 uppercase tracking-wider w-20 py-2.5 px-2 border-b border-slate-200/80 dark:border-slate-800">Aksi</TableHead>
                </TableRow>
              </TableHeader>
              <TableBody>
<TableRow 
                    v-for="(item, idx) in filteredItems" 
                    v-show="!isPurchaseExpanded || item.qty_to_order > 0"
                    :key="idx" 
                    class="group hover:bg-slate-50/80 dark:hover:bg-slate-800/50 transition-colors border-b border-slate-100 dark:border-slate-800/80 last:border-0"
                    :class="{ 'bg-amber-50/80 dark:bg-amber-950/20': route.query.highlight === item.code }"
                    :id="`item-${item.code}`"
                >
                  <TableCell class="text-center align-top py-2.5 px-1.5">
                    <input 
                      v-if="!isDisplayedFullyShipped(item)" 
                      type="checkbox" 
                      class="w-4 h-4 rounded cursor-pointer transition-transform hover:scale-110" 
                      :class="isItemReadyToShip(item) ? 'accent-blue-600' : 'accent-slate-400 opacity-60'"
                      :checked="selectedItemCodes.includes(item.code)" 
                      @change="toggleSelection(item.code)"
                      :title="isItemReadyToShip(item) ? 'Siap Kirim: Barang sudah tiba di Hokiindo / tersedia dari stok' : 'Belum Siap Kirim: Barang belum memiliki data logistik tiba di Hokiindo'"
                    />
                  </TableCell>
                  
                  <TableCell class="py-2.5 px-2.5 align-top">
                    <div class="flex items-center gap-1.5">
                        <span class="font-bold text-slate-900 dark:text-slate-100 text-base font-mono tracking-tight">
                            {{ item.code }}
                        </span>
                        <button @click="copySku(item.code)" class="p-0.5 rounded hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 transition-colors" title="Copy SKU">
                            <component :is="copiedSku === item.code ? CheckCircle2 : Copy" class="w-3.5 h-3.5" :class="copiedSku === item.code ? 'text-emerald-600 dark:text-emerald-400' : ''"/>
                        </button>
                    </div>
                    <div class="text-xs text-slate-600 dark:text-slate-400 mt-0.5 font-medium leading-normal">{{ item.name }}</div>
                    <div v-if="item.admin_note" class="text-[10px] text-slate-400 italic mt-0.5 font-sans">Note: {{ item.admin_note }}</div>
                    
                    <!-- Harga Satuan (Setelah Diskon), Diskon, & Total Harga per Barang -->
                    <div v-if="item.unit_price > 0 || item.total_price > 0" class="mt-1 flex flex-wrap items-center gap-x-1.5 gap-y-0.5 text-[10px] font-sans text-slate-500 dark:text-slate-400">
                        <span>
                            <span class="font-medium text-slate-600 dark:text-slate-300">{{ formatCurrency(item.net_unit_price) }}</span>/{{ item.unit || 'Pcs' }}
                        </span>
                        <span v-if="item.disc_percent || item.disc_cash > 0" class="text-rose-500/90 dark:text-rose-400 font-medium">
                            (Disc {{ item.disc_percent ? `${item.disc_percent}%` : formatCurrency(item.disc_cash) }})
                        </span>
                        <span class="text-slate-300 dark:text-slate-600">&middot;</span>
                        <span>
                            Total <span class="font-semibold text-slate-700 dark:text-slate-200">{{ formatCurrency(item.total_price) }}</span>
                        </span>
                    </div>

                    <!-- Catatan Admin (Internal) -->
                    <div v-if="item.logistics_note && !item.logistics_note.includes('[UNLINKED]') && !item.logistics_note.includes('Auto-synced') && !item.logistics_note.includes('Auto-created')" 
                         class="mt-2 p-2 rounded-lg bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300 text-xs flex items-start gap-1.5 shadow-2xs">
                        <MessageSquare class="w-3.5 h-3.5 text-amber-600 dark:text-amber-400 shrink-0 mt-0.5" />
                        <div class="flex-1 min-w-0">
                            <span class="font-bold text-[10px] uppercase tracking-wider text-amber-700 dark:text-amber-400 block mb-0.5">Catatan Admin:</span>
                            <span class="whitespace-pre-line leading-relaxed text-[11px] font-medium">{{ item.logistics_note }}</span>
                        </div>
                    </div>
                  </TableCell>
                  
                  <TableCell class="text-center align-top py-2.5 px-1 text-slate-900 dark:text-slate-100 font-semibold text-xs md:text-sm font-sans">{{ item.qty_order }}</TableCell>

                  <TableCell class="text-center align-top py-2.5 px-1 text-slate-700 dark:text-slate-300 font-semibold text-xs md:text-sm font-sans">
                      {{ item.parsed_stock_qty }}
                  </TableCell>

                  <TableCell class="text-center align-top py-2.5 px-1 text-red-600 dark:text-red-400 font-semibold text-xs md:text-sm font-sans">
                      {{ getDisplayedQtyShipped(item) }}
                  </TableCell>
                  
                  <TableCell class="text-center align-top py-2.5 px-1 font-semibold text-xs md:text-sm font-sans" :class="getDisplayedQtyRemaining(item) > 0 ? 'text-red-600 dark:text-red-400' : 'text-emerald-600 dark:text-emerald-400'">
                      {{ getDisplayedQtyRemaining(item) }}
                  </TableCell>

                  <TableCell class="pl-4 align-top pt-3">
                    <!-- Loading untuk item yang perlu order (no stock / kurang stock) saat sync HPO -->
                    <div v-if="isSyncing && item.qty_to_order > 0" class="flex items-center gap-2 px-2.5 py-1.5 rounded-md bg-amber-50 border border-amber-200 text-amber-700">
                        <Loader2 class="w-4 h-4 animate-spin" />
                        <span class="text-xs font-medium">Cek PO...</span>
                    </div>
                    <!-- Loading untuk item yang sudah dikirim (cek HDO) -->
                    <div v-else-if="isSyncing && item.qty_shipped > 0 && !getHdoNumber(item)" class="flex items-center gap-2 px-2.5 py-1.5 rounded-md bg-red-50 border border-red-200 text-red-700">
                        <Loader2 class="w-4 h-4 animate-spin" />
                        <span class="text-xs font-medium">Cek Resi...</span>
                    </div>

                    <!-- Status tampil langsung jika stock cukup, atau setelah sync selesai -->
                    <div v-else class="space-y-2">
                        <!-- General Status Badge -->
                        <div v-if="getRowStatus(item).hpbId"
                             @click="router.push('/hpb/' + getRowStatus(item).hpbId)"
                             class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md border text-xs font-semibold shadow-sm cursor-pointer hover:opacity-80 hover:scale-105 active:scale-95 transition-all"
                             :class="getRowStatus(item).class"
                        >
                            <component :is="getRowStatus(item).icon" class="w-3.5 h-3.5" />
                            {{ getRowStatus(item).text }}
                        </div>
                        
                        <!-- Status TERKIRIM: Click badge to toggle HDO details (default collapsed) -->
                        <div v-else-if="isDisplayedFullyShipped(item) && (getHdosForItem(item).length > 0 || item.logistics_hdo)"
                             @click="toggleHdoExpanded(item.code)"
                             class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md border text-xs font-semibold shadow-sm cursor-pointer hover:opacity-85 transition-all select-none"
                             :class="getRowStatus(item).class"
                             :title="isHdoExpanded(item.code) ? 'Klik untuk sembunyikan nomor HDO' : 'Klik untuk lihat nomor HDO'"
                        >
                            <component :is="getRowStatus(item).icon" class="w-3.5 h-3.5" />
                            <span>{{ getRowStatus(item).text }}</span>
                            <ChevronDown class="w-3 h-3 transition-transform duration-200 opacity-70 ml-0.5" 
                                         :class="{ 'rotate-180': isHdoExpanded(item.code) }" />
                        </div>

                        <!-- General Status Badge Lainnya -->
                        <div v-else class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md border text-xs font-semibold shadow-sm" :class="getRowStatus(item).class">
                            <component :is="getRowStatus(item).icon" class="w-3.5 h-3.5" />
                            {{ getRowStatus(item).text }}
                        </div>
                        
                        <!-- HDO (Resi Pengiriman) Info: Langsung tampil jika DIKIRIM SEBAGIAN, atau jika TERKIRIM di-expand -->
                        <template v-if="(!isDisplayedFullyShipped(item) && getDisplayedQtyShipped(item) > 0) || (isDisplayedFullyShipped(item) && isHdoExpanded(item.code))">
                            <!-- Case 1: HDO sudah di-sync dan ditemukan -->
                            <div v-if="getHdosForItem(item).length > 0" class="mt-1 space-y-1">
                                <div v-for="hdo in getHdosForItem(item)" :key="hdo.no" class="bg-red-50/60 dark:bg-red-950/40 border border-dashed border-red-300/80 dark:border-red-800/80 rounded-md p-1.5 px-2 flex items-center justify-between text-xs font-sans">
                                    <div class="flex items-center gap-1.5 min-w-0">
                                        <Truck class="w-3.5 h-3.5 text-red-600 dark:text-red-400 shrink-0" />
                                        <span class="font-bold text-red-700 dark:text-red-300 truncate">{{ hdo.no }}</span>
                                    </div>
                                    <span class="font-bold text-red-800 dark:text-red-200 bg-red-100 dark:bg-red-900/80 px-1.5 py-0.5 rounded text-[11px] shrink-0">
                                        {{ getSingleHdoQty(hdo, item) }} {{ item.unit }}
                                    </span>
                                </div>
                            </div>
                            <!-- Case 2: HDO sedang di-sync (loading) -->
                            <div v-else-if="isHdoSyncing && getDisplayedQtyShipped(item) > 0" class="mt-1 bg-red-50/50 dark:bg-red-950/30 border border-dashed border-red-300/60 dark:border-red-800/60 rounded-md p-1.5 px-2 flex items-center gap-1.5 text-xs text-red-600 font-medium">
                                <Loader2 class="w-3.5 h-3.5 text-red-500 animate-spin shrink-0" />
                                <span>Memuat HDO...</span>
                            </div>
                            <!-- Case 3: Fallback dari DB -->
                            <div v-else-if="getDisplayedQtyShipped(item) > 0 && item.logistics_hdo" class="mt-1 bg-red-50/60 dark:bg-red-950/40 border border-dashed border-red-300/80 dark:border-red-800/80 rounded-md p-1.5 px-2 flex items-center justify-between text-xs font-sans">
                                <div class="flex items-center gap-1.5 min-w-0">
                                    <Truck class="w-3.5 h-3.5 text-red-600 dark:text-red-400 shrink-0" />
                                    <span class="font-bold text-red-700 dark:text-red-300 truncate">{{ item.logistics_hdo }}</span>
                                </div>
                                <span class="font-bold text-red-800 dark:text-red-200 bg-red-100 dark:bg-red-900/80 px-1.5 py-0.5 rounded text-[11px] shrink-0">
                                    {{ item.qty_shipped }} {{ item.unit }}
                                </span>
                            </div>
                        </template>
                        
                        <!-- HPO Number + Logistics Status Combined -->
                        <div v-if="getDisplayedQtyRemaining(item) > 0 && (getNoteType(item.admin_note) !== 'stock' || item.qty_to_order > 0) && getHpoEntries(item).length > 0" class="mt-1 space-y-1.5">
                            <template v-for="(hpo, idx) in getHpoEntries(item)" :key="idx">
                            <div class="bg-white dark:bg-slate-800/80 border border-dashed border-slate-300 dark:border-slate-700 rounded-md p-1.5 px-2 space-y-1 font-sans">
                                <!-- HPO Line: Number & Qty -->
                                <div class="flex items-center justify-between gap-1 text-xs">
                                    <div class="flex items-center gap-1 min-w-0">
                                        <ShoppingCart class="w-3.5 h-3.5 text-emerald-600 dark:text-emerald-400 shrink-0" />
                                        <span class="font-bold text-emerald-700 dark:text-emerald-300 truncate">{{ hpo.poNumber }}</span>
                                    </div>
                                    <div class="flex items-center gap-1 shrink-0">
                                        <span v-if="hpo.quantity" class="font-bold text-red-600 dark:text-red-400 bg-red-50 dark:bg-red-950/40 px-1.5 py-0.5 rounded text-[11px]">
                                            {{ hpo.quantity }} {{ item.unit }}
                                        </span>
                                    </div>
                                </div>

                                <!-- Vendor Row -->
                                <div v-if="hpo.vendorName" class="font-medium text-slate-500 dark:text-slate-400 truncate max-w-[200px] text-[10px]">
                                    🏢 {{ hpo.vendorName }}
                                </div>

                                <!-- Sub-Schedules (Split Deliveries) or Single Status -->
                                <div v-if="getPendingHpoSubSchedules(item, hpo.poNumber).length > 1" class="space-y-1 pt-1 border-t border-slate-100 dark:border-slate-700/60">
                                    <div v-for="(sub, subIdx) in getPendingHpoSubSchedules(item, hpo.poNumber)" :key="subIdx" class="flex items-center justify-between gap-1.5 text-[10px]">
                                        <span class="font-bold text-slate-700 dark:text-slate-300 flex items-center gap-1 shrink-0">
                                            <span class="w-1.5 h-1.5 rounded-full bg-slate-400"></span>
                                            {{ sub.qty ? `${sub.qty} ${item.unit}` : '' }}
                                        </span>
                                        <span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded font-semibold border text-[9.5px] whitespace-nowrap shrink-0"
                                              :class="getLogisticsBadgeClass(sub.status)">
                                            <span class="whitespace-nowrap">{{ sub.status }}</span>
                                            <span v-if="sub.date && sub.date !== '-'" class="opacity-85 font-medium text-[9px] whitespace-nowrap">
                                                ({{ sub.date }})
                                            </span>
                                        </span>
                                    </div>
                                </div>
                                <div v-else-if="getPendingHpoSubSchedules(item, hpo.poNumber).length === 1" class="flex items-center justify-between gap-1.5 text-[11px] flex-wrap pt-0.5">
                                    <span v-if="getPendingHpoSubSchedules(item, hpo.poNumber)[0].qty" class="font-bold text-slate-700 dark:text-slate-300 text-[10px] flex items-center gap-1 shrink-0">
                                        <span class="w-1.5 h-1.5 rounded-full bg-slate-400"></span>
                                        {{ getPendingHpoSubSchedules(item, hpo.poNumber)[0].qty }} {{ item.unit }}
                                    </span>
                                    <span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded font-semibold border text-[10px] whitespace-nowrap shrink-0"
                                          :class="getLogisticsBadgeClass(getPendingHpoSubSchedules(item, hpo.poNumber)[0].status)">
                                        <span class="whitespace-nowrap">{{ getPendingHpoSubSchedules(item, hpo.poNumber)[0].status }}</span>
                                        <span v-if="getPendingHpoSubSchedules(item, hpo.poNumber)[0].date && getPendingHpoSubSchedules(item, hpo.poNumber)[0].date !== '-'" class="opacity-85 font-medium text-[9.5px] whitespace-nowrap">
                                            ({{ getPendingHpoSubSchedules(item, hpo.poNumber)[0].date }})
                                        </span>
                                    </span>
                                </div>
                                <div v-else-if="!getHriInfo(item, hpo.poNumber) && getVisualStatus(getHpoShipment(item, hpo.poNumber)) !== 'Already in Hokiindo Raya'" class="flex items-center gap-1 pt-0.5">
                                    <span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] text-slate-400 dark:text-slate-500 bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 font-medium">
                                        <Clock class="w-3 h-3 text-slate-400 shrink-0" />
                                        Menunggu status logistik
                                    </span>
                                </div>

                                <!-- HRI Received Indicator (Hanya muncul saat barang tiba atau sedang dikirim ke Hokiindo) -->
                                <div v-if="getHriInfo(item, hpo.poNumber) || (getVisualStatus(getHpoShipment(item, hpo.poNumber)) === 'Already in Hokiindo Raya')" class="flex items-center flex-wrap gap-1 pt-0.5">
                                    <template v-if="getHriInfo(item, hpo.poNumber)">
                                        <!-- Sudah scan HRI -->
                                        <CheckCircle2 class="w-3.5 h-3.5 text-emerald-500 dark:text-emerald-400 shrink-0" />
                                        <span class="text-[10px] font-semibold text-emerald-600 dark:text-emerald-400">Tiba di Hokiindo</span>
                                        <span class="text-[10px] text-emerald-500 dark:text-emerald-500 font-normal">
                                            ({{ formatDateSimple(getHriInfo(item, hpo.poNumber)?.trans_date || getHpoShipment(item, hpo.poNumber)?.hokiindo_date) }})
                                        </span>
                                        <!-- Quantity Received Badge -->
                                        <span v-if="getHriInfo(item, hpo.poNumber)?.quantity" class="font-bold text-emerald-800 dark:text-emerald-200 bg-emerald-100 dark:bg-emerald-900/80 px-1.5 py-0.5 rounded text-[10px] shrink-0">
                                            {{ getHriInfo(item, hpo.poNumber).quantity }} {{ item.unit }}
                                        </span>
                                        <!-- Nomor HRI + Link -->
                                        <RouterLink
                                            v-if="getHriInfo(item, hpo.poNumber)?.number"
                                            :to="`/receive-items/${getHriInfo(item, hpo.poNumber).id || encodeURIComponent(getHriInfo(item, hpo.poNumber).number)}`"
                                            class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded bg-emerald-50 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300 border border-emerald-300 dark:border-emerald-700 hover:bg-emerald-100 dark:hover:bg-emerald-900 text-[9.5px] font-bold font-mono transition-colors ml-0.5"
                                            :title="`Lihat Dokumen Penerimaan Barang (${getHriInfo(item, hpo.poNumber).number})`"
                                        >
                                            <span>{{ getHriInfo(item, hpo.poNumber).number }}</span>
                                            <ExternalLink class="w-2.5 h-2.5" />
                                        </RouterLink>
                                    </template>
                                    <template v-else-if="getVisualStatus(getHpoShipment(item, hpo.poNumber)) === 'Already in Hokiindo Raya'">
                                        <!-- Status manual sudah Hokiindo, belum scan HRI -->
                                        <CheckCircle2 class="w-3.5 h-3.5 text-blue-400 dark:text-blue-500 shrink-0" />
                                        <span class="text-[10px] font-semibold text-blue-500 dark:text-blue-400">Sedang dikirim ke Hokiindo</span>
                                        <span class="text-[10px] text-slate-400 dark:text-slate-500 font-normal italic">(Belum diterima)</span>
                                    </template>
                                </div>
                            </div>
                            </template>
                        </div>
                        
                        
                        <!-- Fallback HPO from DB (only if confirmed active in hpoMapping) -->
                        <div v-else-if="getDisplayedQtyRemaining(item) > 0 && (getNoteType(item.admin_note) !== 'stock' || item.qty_to_order > 0) && item.logistics_hpo && !isInvalidPo(item.logistics_hpo) && hpoMapping[item.code]" class="mt-1 space-y-1">
                            <div v-for="hpoStr in item.logistics_hpo.split(',').map(s => s.trim()).filter(s => s && !isInvalidPo(s))" :key="hpoStr" class="bg-white dark:bg-slate-800/80 border border-dashed border-slate-300 dark:border-slate-700 rounded-md p-1.5 px-2 space-y-1 font-sans">
                                <div class="flex items-center justify-between gap-1 text-xs">
                                    <div class="flex items-center gap-1 min-w-0">
                                        <ShoppingCart class="w-3.5 h-3.5 text-emerald-600 dark:text-emerald-400 shrink-0" />
                                        <span class="font-bold text-emerald-700 dark:text-emerald-300 truncate">{{ hpoStr }}</span>
                                    </div>
                                    <span class="font-bold text-red-600 dark:text-red-400 bg-red-50 dark:bg-red-950/40 px-1.5 py-0.5 rounded text-[11px] shrink-0">
                                        {{ item.qty_order }} {{ item.unit }}
                                    </span>
                                </div>
                                <div v-if="getVisualStatus(getHpoShipment(item, hpoStr)) !== 'Already in Hokiindo Raya' && (getHpoDisplayStatus(item, getHpoShipment(item, hpoStr)) || (item.logistics_status && item.logistics_status !== 'Pending Process'))"
                                     class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded font-semibold border text-[10px] whitespace-nowrap shrink-0"
                                     :class="getLogisticsBadgeClass(getHpoDisplayStatus(item, getHpoShipment(item, hpoStr)) || item.logistics_status)">
                                    <span class="whitespace-nowrap">{{ getHpoDisplayStatus(item, getHpoShipment(item, hpoStr)) || (item.logistics_status === 'Follow up with our forwarder' ? 'Ex-Works' : item.logistics_status === 'ETA Port JKT' ? 'ETA JKT' : item.logistics_status === 'Already in siemens Warehouse' ? 'Tiba Dunex' : item.logistics_status === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo' : item.logistics_status) }}</span>
                                    <span v-if="getHpoDisplayDate(item, getHpoShipment(item, hpoStr)) && getHpoDisplayDate(item, getHpoShipment(item, hpoStr)) !== '-'" class="opacity-80 font-normal text-[9.5px] whitespace-nowrap">
                                        ({{ getHpoDisplayDate(item, getHpoShipment(item, hpoStr)) }})
                                    </span>
                                </div>
                                <div v-else-if="getVisualStatus(getHpoShipment(item, hpoStr)) !== 'Already in Hokiindo Raya'" class="flex items-center gap-1 pt-0.5">
                                    <span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] text-slate-400 dark:text-slate-500 bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 font-medium">
                                        <Clock class="w-3 h-3 text-slate-400 shrink-0" />
                                        Menunggu status logistik
                                    </span>
                                </div>
                                <!-- HRI Received Indicator (Hanya muncul saat barang tiba atau sedang dikirim ke Hokiindo) -->
                                <div v-if="getHriInfo(item, hpoStr) || (getVisualStatus(getHpoShipment(item, hpoStr)) === 'Already in Hokiindo Raya')" class="flex items-center flex-wrap gap-1 pt-0.5">
                                    <template v-if="getHriInfo(item, hpoStr)">
                                        <!-- Sudah scan HRI -->
                                        <CheckCircle2 class="w-3.5 h-3.5 text-emerald-500 dark:text-emerald-400 shrink-0" />
                                        <span class="text-[10px] font-semibold text-emerald-600 dark:text-emerald-400">Tiba di Hokiindo</span>
                                        <span class="text-[10px] text-emerald-500 dark:text-emerald-500 font-normal">
                                            ({{ formatDateSimple(getHriInfo(item, hpoStr)?.trans_date || getHpoShipment(item, hpoStr)?.hokiindo_date) }})
                                        </span>
                                        <!-- Quantity Received Badge -->
                                        <span v-if="getHriInfo(item, hpoStr)?.quantity" class="font-bold text-emerald-800 dark:text-emerald-200 bg-emerald-100 dark:bg-emerald-900/80 px-1.5 py-0.5 rounded text-[10px] shrink-0">
                                            {{ getHriInfo(item, hpoStr).quantity }} {{ item.unit }}
                                        </span>
                                        <!-- Nomor HRI + Link -->
                                        <RouterLink
                                            v-if="getHriInfo(item, hpoStr)?.number"
                                            :to="`/receive-items/${getHriInfo(item, hpoStr).id || encodeURIComponent(getHriInfo(item, hpoStr).number)}`"
                                            class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded bg-emerald-50 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300 border border-emerald-300 dark:border-emerald-700 hover:bg-emerald-100 dark:hover:bg-emerald-900 text-[9.5px] font-bold font-mono transition-colors ml-0.5"
                                            :title="`Lihat Dokumen Penerimaan Barang (${getHriInfo(item, hpoStr).number})`"
                                        >
                                            <span>{{ getHriInfo(item, hpoStr).number }}</span>
                                            <ExternalLink class="w-2.5 h-2.5" />
                                        </RouterLink>
                                    </template>
                                    <template v-else-if="getVisualStatus(getHpoShipment(item, hpoStr)) === 'Already in Hokiindo Raya'">
                                        <!-- Status manual sudah Hokiindo, belum scan HRI -->
                                        <CheckCircle2 class="w-3.5 h-3.5 text-blue-400 dark:text-blue-500 shrink-0" />
                                        <span class="text-[10px] font-semibold text-blue-500 dark:text-blue-400">Sedang dikirim ke Hokiindo</span>
                                        <span class="text-[10px] text-slate-400 dark:text-slate-500 font-normal italic">(Belum diterima)</span>
                                    </template>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Warning jika dikirim sebagian tapi belum ada HPO -->
                        <div v-else-if="getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) > 0 && !isSyncing" class="mt-1.5 text-[10px] italic">
                            <!-- Jika stock kurang (perlu order) -->
                            <span v-if="item.qty_to_order > 0" class="text-red-600 dark:text-red-400 flex items-center gap-1">
                                <AlertTriangle class="w-3.5 h-3.5 shrink-0" />
                                Ada kekurangan PO ({{ getDisplayedQtyRemaining(item) }} {{ item.unit }})
                            </span>
                            <!-- Jika stock ready tapi belum dikirim semua -->
                            <span v-else class="text-red-600 dark:text-red-400 flex items-center gap-1">
                                <Info class="w-3.5 h-3.5 shrink-0" />
                                Ada {{ getDisplayedQtyRemaining(item) }} {{ item.unit }} belum dikirim
                            </span>
                        </div>

                        <!-- Warning jika perlu PO tapi belum ada HPO -->
                        <div v-else-if="item.qty_to_order > 0 && !isDisplayedFullyShipped(item) && !isSyncing && getHpoEntries(item).length === 0" class="mt-1.5 text-xs text-red-600 dark:text-red-400 flex items-center gap-1">
                            <Clock class="w-3.5 h-3.5 shrink-0" />
                            Pesanan sudah {{ getDaysSinceOrder() }} hari
                        </div>

                        <!-- Keterangan Kelebihan / Kekurangan Dipesan -->
                        <div v-if="getItemPoDiscrepancy(item)" class="mt-1.5 p-2 rounded-md border text-xs font-sans space-y-0.5"
                             :class="getItemPoDiscrepancy(item).type === 'excess' 
                               ? 'bg-amber-50 dark:bg-amber-950/40 border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300' 
                               : 'bg-red-50 dark:bg-red-950/40 border-red-200 dark:border-red-800 text-red-800 dark:text-red-300'"
                        >
                            <div class="flex items-center gap-1.5 font-bold">
                                <AlertTriangle class="w-3.5 h-3.5 shrink-0" />
                                <span>{{ getItemPoDiscrepancy(item).text }}</span>
                            </div>
                            <div class="text-[11px] opacity-90 pl-5">
                                {{ getItemPoDiscrepancy(item).detail }}
                            </div>
                        </div>
                    </div>
                    
                    <!-- Hold by Customer Indicator -->
                    <div v-if="!isSyncing && item.logistics_status === 'Hold by Customer'" class="text-[11px] font-bold mt-2 p-3 bg-amber-50 dark:bg-amber-900/20 rounded border-l-4 border-amber-500 flex items-center gap-2">
                        <Clock class="w-4 h-4 text-amber-600 dark:text-amber-400" />
                        <div>
                            <div class="text-amber-800 dark:text-amber-300 uppercase tracking-wide">⚠️ HOLD BY CUSTOMER</div>
                            <div class="text-amber-600 dark:text-amber-400 text-[10px] mt-0.5 font-normal">Item ditunda oleh customer</div>
                        </div>
                    </div>
                  </TableCell>
                  
                  <TableCell class="text-right pr-6 align-top pt-3">
                    <div class="flex items-center gap-2 justify-end">
                      <Button 
                        v-if="!isSyncing && needsOrdering(item) && !hasHpb(item.code) && isInCart(item.code)" 
                        size="sm" 
                        variant="outline" 
                        class="h-8 px-2.5 rounded border-green-300 dark:border-green-800 text-green-600 dark:text-green-400 bg-green-50/30 dark:bg-green-950/10 hover:bg-green-100 dark:hover:bg-green-900/20 transition-all flex items-center gap-1 shadow-sm cursor-pointer"
                        title="Lihat di Rencana Pembelian"
                        @click="router.push('/cart')"
                      >
                        <CheckCircle2 class="w-3.5 h-3.5" />
                        <span class="text-xs font-bold">Di Keranjang</span>
                      </Button>
                      <Button 
                        v-else-if="!isSyncing && needsOrdering(item) && !hasHpb(item.code) && canWrite" 
                        size="sm" 
                        variant="outline" 
                        class="h-8 px-2.5 rounded border-amber-300 dark:border-amber-700/50 text-amber-600 dark:text-amber-400 hover:text-amber-700 dark:hover:text-amber-300 hover:bg-amber-50 dark:hover:bg-amber-950/20 transition-all flex items-center gap-1 bg-white dark:bg-slate-800 shadow-sm" 
                        @click="addToPurchaseCart(item)"
                        :disabled="isAddingToCart === item.code"
                      >
                        <Loader2 v-if="isAddingToCart === item.code" class="w-3.5 h-3.5 animate-spin" />
                        <ShoppingCart v-else class="w-3.5 h-3.5" />
                        <span class="text-xs font-bold">{{ isAddingToCart === item.code ? 'Memproses...' : '+ Keranjang' }}</span>
                      </Button>
                      <Button v-if="!isSyncing && canWrite" size="sm" variant="outline" class="h-8 px-3 rounded border-gray-300 dark:border-slate-600 text-gray-600 dark:text-slate-400 hover:text-red-600 dark:hover:text-red-400 hover:border-red-600 dark:hover:border-red-400 hover:bg-red-50 dark:hover:bg-red-900/20 transition-all bg-white dark:bg-slate-800 flex items-center gap-1.5" @click="openActionModal(item)"><Edit class="w-3.5 h-3.5"/><span class="text-xs font-bold">Edit</span></Button>
                    </div>
                  </TableCell>
                </TableRow>
                <TableRow v-if="filteredItems.length === 0">
                  <TableCell colspan="8" class="text-center py-12 text-slate-500">
                    <div class="flex flex-col items-center justify-center">
                      <template v-if="isAccurateDegraded">
                        <AlertTriangle class="w-8 h-8 text-amber-500 mb-2" />
                        <p class="text-sm font-semibold text-slate-800 dark:text-slate-200">Detail baris barang sedang menunggu respons Accurate</p>
                        <p class="text-xs text-slate-400 mt-1 max-w-md">Server detail Accurate Online sedang lambat (&gt; 20s). Data transaksi utama (Customer, PO, Nilai & Status) berhasil dimuat. Silakan klik tombol di bawah untuk memuat ulang rincian barang.</p>
                        <button @click="fetchDetail(false, true)" class="mt-3 px-3.5 py-1.5 text-xs font-semibold bg-amber-600 hover:bg-amber-700 text-white rounded-lg transition-colors cursor-pointer flex items-center gap-1.5 shadow-xs">
                          <RefreshCw class="w-3.5 h-3.5" />
                          <span>Coba Muat Ulang Detail Item</span>
                        </button>
                      </template>
                      <template v-else>
                        <Search class="w-8 h-8 text-slate-300 dark:text-slate-600 mb-2" />
                        <p class="text-sm font-semibold">Produk tidak ditemukan</p>
                        <p class="text-xs text-slate-400 mt-1">Coba gunakan kata kunci pencarian lain atau ubah filter status.</p>
                      </template>
                    </div>
                  </TableCell>
                </TableRow>
              </TableBody>
            </Table>
            </div>
          </div>

          <!-- Mobile View (Card Layout) -->
          <div class="md:hidden overflow-y-auto flex-1 p-4 space-y-4 bg-slate-50/50 dark:bg-slate-900/30">
            <div v-if="filteredItems.length === 0" class="text-center py-12 text-slate-500 bg-white dark:bg-slate-900 rounded-xl border border-slate-200/60 dark:border-slate-800 p-6">
              <template v-if="isAccurateDegraded">
                <AlertTriangle class="w-8 h-8 text-amber-500 mx-auto mb-2" />
                <p class="text-sm font-semibold text-slate-800 dark:text-slate-200">Detail rincian barang sedang dimuat dari Accurate</p>
                <p class="text-xs text-slate-400 mt-1 max-w-xs mx-auto">Server detail Accurate sedang lambat (&gt; 20s). Data transaksi utama berhasil dimuat.</p>
                <button @click="fetchDetail(false, true)" class="mt-3 mx-auto px-3.5 py-1.5 text-xs font-semibold bg-amber-600 hover:bg-amber-700 text-white rounded-lg transition-colors cursor-pointer flex items-center gap-1.5 shadow-xs">
                  <RefreshCw class="w-3.5 h-3.5" />
                  <span>Coba Muat Ulang</span>
                </button>
              </template>
              <template v-else>
                <Search class="w-8 h-8 text-slate-300 dark:text-slate-600 mx-auto mb-2" />
                <p class="text-sm font-semibold">Produk tidak ditemukan</p>
                <p class="text-xs text-slate-400 mt-1">Coba gunakan kata kunci pencarian lain atau ubah filter status.</p>
              </template>
            </div>
            
            <div v-else 
                 v-for="(item, idx) in filteredItems" 
                 v-show="!isPurchaseExpanded || item.qty_to_order > 0"
                 :key="idx" 
                 class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200/80 dark:border-slate-800 shadow-sm relative space-y-4 transition-all"
                 :class="{ 'border-yellow-400 dark:border-yellow-600 bg-yellow-50/30 dark:bg-yellow-950/20': route.query.highlight === item.code }"
                 :id="`item-mob-${item.code}`"
            >
              <!-- Card Top: Checkbox, SKU, and Action -->
              <div class="flex items-start justify-between gap-3">
                <div class="flex items-center gap-3">
                  <input v-if="!isDisplayedFullyShipped(item)" 
                         type="checkbox" 
                         class="w-5 h-5 rounded cursor-pointer" 
                         :class="isItemReadyToShip(item) ? 'accent-blue-600' : 'accent-slate-400 opacity-60'"
                         :checked="selectedItemCodes.includes(item.code)" 
                         @change="toggleSelection(item.code)"
                         :title="isItemReadyToShip(item) ? 'Siap Kirim: Barang sudah tiba di Hokiindo / tersedia dari stok' : 'Belum Siap Kirim: Barang belum memiliki data logistik tiba di Hokiindo'" />
                  <div class="flex items-center gap-1.5">
                    <span class="font-bold text-gray-900 dark:text-slate-200 text-sm font-mono tracking-tight">{{ item.code }}</span>
                    <button @click="copySku(item.code)" class="p-1.5 rounded hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 transition-colors" title="Copy SKU">
                      <component :is="copiedSku === item.code ? CheckCircle2 : Copy" class="w-3.5 h-3.5" :class="copiedSku === item.code ? 'text-green-600 dark:text-green-400' : ''"/>
                    </button>
                  </div>
                </div>
                
                <!-- Action Button (Edit) -->
                <div class="flex items-center gap-1.5 shrink-0">
                  <Button 
                    v-if="!isSyncing && needsOrdering(item) && !hasHpb(item.code) && isInCart(item.code)" 
                    size="sm" 
                    variant="outline" 
                    class="h-8 w-8 p-0 rounded-lg border-green-300 dark:border-green-800 text-green-600 dark:text-green-400 bg-green-50/30 dark:bg-green-950/10 hover:bg-green-100 dark:hover:bg-green-900/20 flex items-center justify-center shadow-sm cursor-pointer"
                    title="Lihat di Rencana Pembelian"
                    @click="router.push('/cart')"
                  >
                    <CheckCircle2 class="w-3.5 h-3.5" />
                  </Button>
                  <Button 
                    v-else-if="!isSyncing && needsOrdering(item) && !hasHpb(item.code) && canWrite" 
                    size="sm" 
                    variant="outline" 
                    class="h-8 w-8 p-0 rounded-lg border-amber-300 dark:border-amber-700/50 text-amber-600 dark:text-amber-400 hover:text-amber-700 dark:hover:text-amber-300 hover:bg-amber-50 dark:hover:bg-amber-950/20 bg-white dark:bg-slate-800 flex items-center justify-center shadow-sm" 
                    @click="addToPurchaseCart(item)"
                    :disabled="isAddingToCart === item.code"
                    title="Masukkan ke keranjang"
                  >
                    <Loader2 v-if="isAddingToCart === item.code" class="w-3.5 h-3.5 animate-spin" />
                    <ShoppingCart v-else class="w-3.5 h-3.5" />
                  </Button>
                  <Button v-if="!isSyncing && canWrite" size="sm" variant="outline" class="h-8 px-2.5 rounded-lg border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-400 hover:text-red-600 dark:hover:text-red-400 hover:border-red-600 bg-white dark:bg-slate-800 flex items-center gap-1 shadow-sm transition-all" @click="openActionModal(item)">
                    <Edit class="w-3.5 h-3.5"/>
                    <span class="text-xs font-bold">Edit</span>
                  </Button>
                </div>
              </div>

              <!-- Product Name -->
              <div class="text-xs font-medium text-slate-700 dark:text-slate-300 leading-relaxed">
                {{ item.name }}
              </div>
              
              <!-- SKU Admin Note if exists -->
              <div v-if="item.admin_note" class="text-[10px] text-slate-500 bg-slate-50 dark:bg-slate-800/40 p-2 rounded-lg border border-slate-100 dark:border-slate-800/60 leading-normal">
                <span class="font-semibold text-slate-400 block mb-0.5">Admin Note:</span>
                {{ item.admin_note }}
              </div>

              <!-- Harga Satuan (Setelah Diskon), Diskon, & Total Harga per Barang (Mobile) -->
              <div v-if="item.unit_price > 0 || item.total_price > 0" class="flex flex-wrap items-center gap-x-1.5 gap-y-0.5 text-[10px] font-sans text-slate-500 dark:text-slate-400">
                <span>
                  <span class="font-medium text-slate-600 dark:text-slate-300">{{ formatCurrency(item.net_unit_price) }}</span>/{{ item.unit || 'Pcs' }}
                </span>
                <span v-if="item.disc_percent || item.disc_cash > 0" class="text-rose-500/90 dark:text-rose-400 font-medium">
                  (Disc {{ item.disc_percent ? `${item.disc_percent}%` : formatCurrency(item.disc_cash) }})
                </span>
                <span class="text-slate-300 dark:text-slate-600">&middot;</span>
                <span>
                  Total <span class="font-semibold text-slate-700 dark:text-slate-200">{{ formatCurrency(item.total_price) }}</span>
                </span>
              </div>

              <!-- Catatan Admin (Internal) -->
              <div v-if="item.logistics_note && !item.logistics_note.includes('[UNLINKED]') && !item.logistics_note.includes('Auto-synced') && !item.logistics_note.includes('Auto-created')" 
                   class="p-2.5 rounded-xl bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300 text-xs flex items-start gap-1.5 shadow-2xs">
                <MessageSquare class="w-3.5 h-3.5 text-amber-600 dark:text-amber-400 shrink-0 mt-0.5" />
                <div class="flex-1 min-w-0">
                  <span class="font-bold text-[10px] uppercase tracking-wider text-amber-700 dark:text-amber-400 block mb-0.5">Catatan Admin:</span>
                  <span class="whitespace-pre-line leading-relaxed text-[11px] font-medium">{{ item.logistics_note }}</span>
                </div>
              </div>


              <div class="border-t border-slate-100 dark:border-slate-800 my-1"></div>

              <!-- Metrics Stats Section -->
              <div class="grid grid-cols-2 gap-3">
                <!-- Qty Order -->
                <div class="bg-slate-50/50 dark:bg-slate-800/30 p-2.5 rounded-xl border border-slate-100 dark:border-slate-800/60">
                  <div class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Qty Order</div>
                  <div class="text-sm font-extrabold text-slate-900 dark:text-white mt-0.5">{{ item.qty_order }} <span class="text-[10px] font-normal text-slate-500">{{ item.unit }}</span></div>
                </div>
                <!-- Stock Gudang -->
                <div class="bg-slate-50/50 dark:bg-slate-800/30 p-2.5 rounded-xl border border-slate-100 dark:border-slate-800/60">
                  <div class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Stok Gudang</div>
                  <div class="text-sm font-extrabold text-slate-900 dark:text-white mt-0.5">{{ item.parsed_stock_qty }} <span class="text-[10px] font-normal text-slate-500">{{ item.unit }}</span></div>
                </div>
                <!-- Terkirim -->
                <div class="bg-red-50/20 dark:bg-red-900/10 p-2.5 rounded-xl border border-red-100/50 dark:border-red-900/20">
                  <div class="text-[10px] font-bold text-red-500 dark:text-red-400 uppercase tracking-wider">Terkirim</div>
                  <div class="text-sm font-extrabold text-red-600 dark:text-red-400 mt-0.5">{{ getDisplayedQtyShipped(item) }} <span class="text-[10px] font-normal text-red-500">{{ item.unit }}</span></div>
                </div>
                <!-- Sisa Kirim -->
                <div class="p-2.5 rounded-xl border" :class="getDisplayedQtyRemaining(item) > 0 ? 'bg-red-50/20 dark:bg-red-900/10 border-red-100/50 dark:border-red-900/20' : 'bg-emerald-50/20 dark:bg-emerald-900/10 border-emerald-100/50 dark:border-emerald-900/20'">
                  <div class="text-[10px] font-bold uppercase tracking-wider" :class="getDisplayedQtyRemaining(item) > 0 ? 'text-red-500 dark:text-red-400' : 'text-emerald-500 dark:text-emerald-400'">Sisa Kirim</div>
                  <div class="text-sm font-extrabold mt-0.5" :class="getDisplayedQtyRemaining(item) > 0 ? 'text-red-600 dark:text-red-400' : 'text-emerald-600 dark:text-emerald-400'">{{ getDisplayedQtyRemaining(item) }} <span class="text-[10px] font-normal">{{ item.unit }}</span></div>
                </div>
              </div>

              <!-- General Logistics Status Section -->
              <div class="space-y-3 pt-1">
                <!-- Check PO/HDO Loading -->
                <div v-if="isSyncing && item.qty_to_order > 0" class="flex items-center gap-2 px-3 py-2 rounded-xl bg-amber-50 dark:bg-amber-950/20 border border-amber-100 dark:border-amber-950 text-amber-700 dark:text-amber-400 text-xs font-semibold">
                  <Loader2 class="w-4 h-4 animate-spin" />
                  <span>Checking purchase order...</span>
                </div>
                <div v-else-if="isSyncing && item.qty_shipped > 0 && !getHdoNumber(item)" class="flex items-center gap-2 px-3 py-2 rounded-xl bg-red-50 dark:bg-red-950/20 border border-red-100 dark:border-red-950 text-red-700 dark:text-red-400 text-xs font-semibold">
                  <Loader2 class="w-4 h-4 animate-spin" />
                  <span>Checking shipment logs...</span>
                </div>
                
                <div v-else class="space-y-3">
                  <!-- General Status Badge -->
                  <div>
                    <div v-if="getRowStatus(item).hpbId"
                         @click="router.push('/hpb/' + getRowStatus(item).hpbId)"
                         class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl border text-xs font-bold shadow-sm cursor-pointer hover:opacity-80 transition-all" 
                         :class="getRowStatus(item).class"
                    >
                      <component :is="getRowStatus(item).icon" class="w-4 h-4" />
                      {{ getRowStatus(item).text }}
                    </div>
                    <!-- Status TERKIRIM: Click badge to toggle HDO details (default collapsed) -->
                    <div v-else-if="isDisplayedFullyShipped(item) && (getHdosForItem(item).length > 0 || item.logistics_hdo)"
                         @click="toggleHdoExpanded(item.code)"
                         class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl border text-xs font-bold shadow-sm cursor-pointer hover:opacity-85 transition-all select-none" 
                         :class="getRowStatus(item).class"
                    >
                      <component :is="getRowStatus(item).icon" class="w-4 h-4" />
                      <span>{{ getRowStatus(item).text }}</span>
                      <ChevronDown class="w-3.5 h-3.5 transition-transform duration-200 opacity-70 ml-0.5" 
                                   :class="{ 'rotate-180': isHdoExpanded(item.code) }" />
                    </div>
                    <!-- General Status Badge Lainnya -->
                    <div v-else class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl border text-xs font-bold shadow-sm" :class="getRowStatus(item).class">
                      <component :is="getRowStatus(item).icon" class="w-4 h-4" />
                      {{ getRowStatus(item).text }}
                    </div>
                  </div>

                  <!-- HDO List: Langsung tampil jika DIKIRIM SEBAGIAN, atau jika TERKIRIM di-expand -->
                  <template v-if="(!isDisplayedFullyShipped(item) && getDisplayedQtyShipped(item) > 0) || (isDisplayedFullyShipped(item) && isHdoExpanded(item.code))">
                    <div v-if="getHdosForItem(item).length > 0" class="space-y-2">
                      <div v-for="hdo in getHdosForItem(item)" :key="hdo.no" class="bg-red-50/50 dark:bg-red-950/20 border border-red-200 dark:border-red-900 rounded-xl p-3">
                        <div class="flex items-center gap-2 mb-2 pb-2 border-b border-dashed border-red-100 dark:border-red-900/60">
                          <Truck class="w-3.5 h-3.5 text-red-600 dark:text-red-400" />
                          <span class="text-[10px] font-bold text-red-500 uppercase tracking-wider">HDO Pengiriman</span>
                        </div>
                        <div class="flex items-center justify-between">
                          <span class="text-xs font-mono font-bold text-red-700 dark:text-red-300">{{ hdo.no }}</span>
                          <span class="text-xs font-bold text-red-800 dark:text-red-200 bg-red-100 dark:bg-red-900/60 px-2 py-0.5 rounded-lg border border-red-200/50 dark:border-red-800">{{ getSingleHdoQty(hdo, item) }} {{ item.unit }}</span>
                        </div>
                      </div>
                    </div>
                    
                    <div v-else-if="isHdoSyncing && getDisplayedQtyShipped(item) > 0" class="bg-red-50/50 dark:bg-red-950/20 border border-red-200 dark:border-red-900 rounded-xl p-3 flex items-center gap-2">
                      <Loader2 class="w-4 h-4 text-red-400 animate-spin" />
                      <span class="text-xs text-red-500 font-medium">Memuat data HDO...</span>
                    </div>
                    
                    <div v-else-if="getDisplayedQtyShipped(item) > 0 && item.logistics_hdo" class="bg-red-50/50 dark:bg-red-950/20 border border-red-200 dark:border-red-900 rounded-xl p-3">
                      <div class="flex items-center gap-2 mb-2 pb-2 border-b border-dashed border-red-100 dark:border-red-900/60">
                        <Truck class="w-3.5 h-3.5 text-red-600 dark:text-red-400" />
                        <span class="text-[10px] font-bold text-red-500 uppercase tracking-wider">HDO Pengiriman</span>
                      </div>
                      <div class="flex items-center justify-between">
                        <span class="text-xs font-mono font-bold text-red-700 dark:text-red-300">{{ item.logistics_hdo }}</span>
                        <span class="text-xs font-bold text-red-800 dark:text-red-200 bg-red-100 dark:bg-red-900/60 px-2 py-0.5 rounded-lg border border-red-200/50 dark:border-red-800">{{ item.qty_shipped }} {{ item.unit }}</span>
                      </div>
                    </div>
                  </template>

                  <!-- HPO List -->
                  <!-- Only show HPO list if item has remaining qty to ship -->
                  <div v-if="getDisplayedQtyRemaining(item) > 0 && (getNoteType(item.admin_note) !== 'stock' || item.qty_to_order > 0) && getHpoEntries(item).length > 0" class="space-y-2">
                    <div v-for="(hpo, idx) in getHpoEntries(item)" :key="idx" class="bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl p-3 shadow-sm space-y-2">
                      <div class="flex items-center gap-2 mb-2 pb-2 border-b border-dashed border-slate-100 dark:border-slate-700">
                        <ShoppingCart class="w-3.5 h-3.5 text-green-600 dark:text-green-400" />
                        <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">PO Siemens</span>
                      </div>
                      <div class="flex items-center justify-between gap-2">
                        <span class="text-xs font-mono font-bold text-slate-800 dark:text-slate-200 truncate">{{ hpo.poNumber }}</span>
                        <div class="flex items-center gap-1 shrink-0">
                          <span class="text-xs font-extrabold text-red-600 dark:text-red-400 whitespace-nowrap bg-red-50 dark:bg-red-950/20 px-2 py-0.5 rounded-lg border border-red-100 dark:border-red-950/60">{{ hpo.quantity }} {{ item.unit }}</span>
                        </div>
                      </div>
                      
                      <div v-if="hpo.vendorName" class="mt-1 flex">
                        <span class="inline-flex items-center px-2 py-0.5 rounded text-[10px] font-semibold bg-slate-100 text-slate-800 dark:bg-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-600">
                          🏢 {{ hpo.vendorName }}
                        </span>
                      </div>

                      <!-- Sub-Schedules (Split Deliveries) or Single Status -->
                      <div v-if="getPendingHpoSubSchedules(item, hpo.poNumber).length > 1" class="space-y-1.5 pt-1.5 border-t border-slate-100 dark:border-slate-700/60">
                        <div v-for="(sub, subIdx) in getPendingHpoSubSchedules(item, hpo.poNumber)" :key="subIdx" class="flex items-center justify-between gap-2 text-xs">
                          <span class="font-bold text-slate-700 dark:text-slate-300 flex items-center gap-1.5">
                            <span class="w-1.5 h-1.5 rounded-full bg-slate-400"></span>
                            {{ sub.qty ? `${sub.qty} ${item.unit}` : '' }}
                          </span>
                          <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded font-semibold border text-xs whitespace-nowrap"
                                :class="getLogisticsBadgeClass(sub.status)">
                            <span>{{ sub.status }}</span>
                            <span v-if="sub.date && sub.date !== '-'" class="opacity-85 font-medium text-[11px]">
                              ({{ sub.date }})
                            </span>
                          </span>
                        </div>
                      </div>
                      <div v-else-if="getPendingHpoSubSchedules(item, hpo.poNumber).length === 1" class="flex items-center justify-between gap-2 pt-1">
                        <span v-if="getPendingHpoSubSchedules(item, hpo.poNumber)[0].qty" class="font-bold text-slate-700 dark:text-slate-300 text-xs flex items-center gap-1.5">
                          <span class="w-1.5 h-1.5 rounded-full bg-slate-400"></span>
                          {{ getPendingHpoSubSchedules(item, hpo.poNumber)[0].qty }} {{ item.unit }}
                        </span>
                        <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded font-semibold border text-xs whitespace-nowrap"
                              :class="getLogisticsBadgeClass(getPendingHpoSubSchedules(item, hpo.poNumber)[0].status)">
                          <span>{{ getPendingHpoSubSchedules(item, hpo.poNumber)[0].status }}</span>
                          <span v-if="getPendingHpoSubSchedules(item, hpo.poNumber)[0].date && getPendingHpoSubSchedules(item, hpo.poNumber)[0].date !== '-'" class="opacity-85 font-medium text-[11px]">
                            ({{ getPendingHpoSubSchedules(item, hpo.poNumber)[0].date }})
                          </span>
                        </span>
                      </div>
                      <div v-else-if="!getHriInfo(item, hpo.poNumber) && getVisualStatus(getHpoShipment(item, hpo.poNumber)) !== 'Already in Hokiindo Raya'" class="flex items-center gap-1 pt-1">
                        <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-xs text-slate-400 dark:text-slate-500 bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 font-medium">
                          <Clock class="w-3.5 h-3.5 text-slate-400 shrink-0" />
                          Menunggu status logistik
                        </span>
                      </div>

                      <!-- Mobile HRI / Hokiindo Arrival Indicator -->
                      <div v-if="getHriInfo(item, hpo.poNumber) || (getVisualStatus(getHpoShipment(item, hpo.poNumber)) === 'Already in Hokiindo Raya')" class="flex items-center flex-wrap gap-1.5 pt-1 border-t border-slate-100 dark:border-slate-700/60">
                        <template v-if="getHriInfo(item, hpo.poNumber)">
                          <CheckCircle2 class="w-3.5 h-3.5 text-emerald-500 shrink-0" />
                          <span class="text-xs font-semibold text-emerald-600 dark:text-emerald-400">Tiba di Hokiindo</span>
                          <span class="text-xs text-emerald-500 font-normal">({{ formatDateSimple(getHriInfo(item, hpo.poNumber)?.trans_date || getHpoShipment(item, hpo.poNumber)?.hokiindo_date) }})</span>
                          <span v-if="getHriInfo(item, hpo.poNumber)?.quantity" class="font-bold text-emerald-800 dark:text-emerald-200 bg-emerald-100 dark:bg-emerald-900/80 px-1.5 py-0.5 rounded text-[10px] shrink-0">
                            {{ getHriInfo(item, hpo.poNumber).quantity }} {{ item.unit }}
                          </span>
                          <RouterLink
                            v-if="getHriInfo(item, hpo.poNumber)?.number"
                            :to="`/receive-items/${getHriInfo(item, hpo.poNumber).id || encodeURIComponent(getHriInfo(item, hpo.poNumber).number)}`"
                            class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded bg-emerald-50 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300 border border-emerald-300 dark:border-emerald-700 hover:bg-emerald-100 dark:hover:bg-emerald-900 text-[10px] font-bold font-mono transition-colors ml-0.5"
                            :title="`Lihat Dokumen Penerimaan Barang (${getHriInfo(item, hpo.poNumber).number})`"
                          >
                            <span>{{ getHriInfo(item, hpo.poNumber).number }}</span>
                            <ExternalLink class="w-3 h-3" />
                          </RouterLink>
                        </template>
                        <template v-else-if="getVisualStatus(getHpoShipment(item, hpo.poNumber)) === 'Already in Hokiindo Raya'">
                          <CheckCircle2 class="w-3.5 h-3.5 text-blue-400 shrink-0" />
                          <span class="text-xs font-semibold text-blue-500 dark:text-blue-400">Sedang dikirim ke Hokiindo</span>
                          <span class="text-xs text-slate-400 font-normal italic">(Belum diterima)</span>
                        </template>
                      </div>
                    </div>
                  </div>



                  <!-- Fallback HPO from DB (imported status/manual PO) -->
                  <!-- Only show if item has remaining qty to ship and confirmed active in hpoMapping -->
                  <div v-else-if="getDisplayedQtyRemaining(item) > 0 && (getNoteType(item.admin_note) !== 'stock' || item.qty_to_order > 0) && item.logistics_hpo && !isInvalidPo(item.logistics_hpo) && hpoMapping[item.code]" class="space-y-2">
                    <div v-for="hpoStr in item.logistics_hpo.split(',').map(s => s.trim()).filter(s => s && !isInvalidPo(s))" :key="hpoStr" class="bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl p-3 shadow-sm">
                      <div class="flex items-center gap-2 mb-2 pb-2 border-b border-dashed border-slate-100 dark:border-slate-700">
                        <ShoppingCart class="w-3.5 h-3.5 text-green-600 dark:text-green-400" />
                        <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">PO Siemens</span>
                      </div>
                      <div class="flex items-center justify-between gap-2">
                        <span class="text-xs font-mono font-bold text-slate-800 dark:text-slate-200 truncate">{{ hpoStr }}</span>
                        <span class="text-xs font-extrabold text-red-600 dark:text-red-400 bg-red-50 dark:bg-red-950/20 px-2 py-0.5 rounded-lg border border-red-100 dark:border-red-950/60">{{ item.qty_order }} {{ item.unit }}</span>
                      </div>

                      <!-- Logistics status if exists -->
                      <div v-if="getVisualStatus(getHpoShipment(item, hpoStr)) !== 'Already in Hokiindo Raya' && item.logistics_status && item.logistics_status !== 'Pending Process'" class="mt-2">
                        <div class="flex items-center justify-between gap-1.5 px-2 py-1 rounded-lg border text-[10px] whitespace-nowrap"
                             :class="getLogisticsBadgeClass(item.logistics_status)">
                          <div class="flex items-center gap-1 min-w-0">
                            <span class="font-bold whitespace-nowrap">
                              {{ item.logistics_status === 'Follow up with our forwarder' ? 'Ex-Works' : item.logistics_status === 'ETA Port JKT' ? 'ETA JKT' : item.logistics_status === 'Already in siemens Warehouse' ? 'Tiba Dunex' : item.logistics_status === 'Already in Hokiindo Raya' ? 'Tiba Hokiindo' : item.logistics_status }}
                            </span>
                            <span v-if="formatDateSimple(item.exwork_date || item.eta_date || item.dunex_date || item.hokiindo_date || item.logistics_date)" class="opacity-85 font-medium text-[9.5px] whitespace-nowrap">
                              ({{ formatDateSimple(item.exwork_date || item.eta_date || item.dunex_date || item.hokiindo_date || item.logistics_date) }})
                            </span>
                          </div>
                          <span v-if="item.exwork_waiting && item.logistics_status === 'Follow up with our forwarder'"
                                class="text-[9.5px] font-semibold text-amber-700 dark:text-amber-300 whitespace-nowrap shrink-0">
                            ⏳ Waiting
                          </span>
                        </div>
                      </div>
                      <div v-else-if="getVisualStatus(getHpoShipment(item, hpoStr)) !== 'Already in Hokiindo Raya'" class="mt-2 flex items-center gap-1">
                        <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-xs text-slate-400 dark:text-slate-500 bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 font-medium">
                          <Clock class="w-3.5 h-3.5 text-slate-400 shrink-0" />
                          Menunggu status logistik
                        </span>
                      </div>
                      <!-- Mobile HRI / Hokiindo Arrival Indicator -->
                      <div v-if="getHriInfo(item, hpoStr) || (getVisualStatus(getHpoShipment(item, hpoStr)) === 'Already in Hokiindo Raya')" class="flex items-center flex-wrap gap-1.5 pt-1 border-t border-slate-100 dark:border-slate-700/60 mt-2">
                        <template v-if="getHriInfo(item, hpoStr)">
                          <CheckCircle2 class="w-3.5 h-3.5 text-emerald-500 shrink-0" />
                          <span class="text-xs font-semibold text-emerald-600 dark:text-emerald-400">Tiba di Hokiindo</span>
                          <span class="text-xs text-emerald-500 font-normal">({{ formatDateSimple(getHriInfo(item, hpoStr)?.trans_date || getHpoShipment(item, hpoStr)?.hokiindo_date) }})</span>
                          <span v-if="getHriInfo(item, hpoStr)?.quantity" class="font-bold text-emerald-800 dark:text-emerald-200 bg-emerald-100 dark:bg-emerald-900/80 px-1.5 py-0.5 rounded text-[10px] shrink-0">
                            {{ getHriInfo(item, hpoStr).quantity }} {{ item.unit }}
                          </span>
                          <RouterLink
                            v-if="getHriInfo(item, hpoStr)?.number"
                            :to="`/receive-items/${getHriInfo(item, hpoStr).id || encodeURIComponent(getHriInfo(item, hpoStr).number)}`"
                            class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded bg-emerald-50 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300 border border-emerald-300 dark:border-emerald-700 hover:bg-emerald-100 dark:hover:bg-emerald-900 text-[10px] font-bold font-mono transition-colors ml-0.5"
                            :title="`Lihat Dokumen Penerimaan Barang (${getHriInfo(item, hpoStr).number})`"
                          >
                            <span>{{ getHriInfo(item, hpoStr).number }}</span>
                            <ExternalLink class="w-3 h-3" />
                          </RouterLink>
                        </template>
                        <template v-else-if="getVisualStatus(getHpoShipment(item, hpoStr)) === 'Already in Hokiindo Raya'">
                          <CheckCircle2 class="w-3.5 h-3.5 text-blue-400 shrink-0" />
                          <span class="text-xs font-semibold text-blue-500 dark:text-blue-400">Sedang dikirim ke Hokiindo</span>
                          <span class="text-xs text-slate-400 font-normal italic">(Belum diterima)</span>
                        </template>
                      </div>
                    </div>
                  </div>

                  <!-- Alert if partial shipped but no PO/ready -->
                  <div v-else-if="getDisplayedQtyShipped(item) > 0 && getDisplayedQtyRemaining(item) > 0 && !isSyncing" class="text-[11px] italic p-2 bg-slate-50 dark:bg-slate-800/40 rounded-lg">
                    <span v-if="item.qty_to_order > 0" class="text-red-600 dark:text-red-400 flex items-center gap-1.5">
                      <AlertTriangle class="w-3.5 h-3.5" />
                      Ada kekurangan PO ({{ getDisplayedQtyRemaining(item) }} {{ item.unit }})
                    </span>
                    <span v-else class="text-red-600 dark:text-red-400 flex items-center gap-1.5">
                      <Info class="w-3.5 h-3.5" />
                      Ada {{ getDisplayedQtyRemaining(item) }} {{ item.unit }} belum dikirim
                    </span>
                  </div>

                  <!-- Alert if old items need PO -->
                  <div v-else-if="item.qty_to_order > 0 && !isDisplayedFullyShipped(item) && !isSyncing && getHpoEntries(item).length === 0" class="text-[11px] text-red-600 dark:text-red-400 flex items-center gap-1.5">
                    <Clock class="w-3.5 h-3.5" />
                    <span>Pesanan sudah {{ getDaysSinceOrder() }} hari</span>
                  </div>

                  <!-- Hold by Customer Notification -->
                  <div v-if="!isSyncing && item.logistics_status === 'Hold by Customer'" class="text-[11px] font-bold p-3 bg-amber-50 dark:bg-amber-900/20 border-l-4 border-amber-500 rounded-lg flex items-center gap-2">
                    <Clock class="w-4 h-4 text-amber-600 dark:text-amber-400 shrink-0" />
                    <div>
                      <div class="text-amber-800 dark:text-amber-300">⚠️ HOLD BY CUSTOMER</div>
                      <div class="text-[10px] text-amber-600 dark:text-amber-400 mt-0.5 font-normal">Item ditunda oleh customer</div>
                    </div>
                  </div>

                  <!-- Keterangan Kelebihan / Kekurangan Dipesan -->
                  <div v-if="getItemPoDiscrepancy(item)" class="mt-2 p-2.5 rounded-xl border text-xs font-sans space-y-0.5"
                       :class="getItemPoDiscrepancy(item).type === 'excess' 
                         ? 'bg-amber-50 dark:bg-amber-950/40 border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300' 
                         : 'bg-red-50 dark:bg-red-950/40 border-red-200 dark:border-red-800 text-red-800 dark:text-red-300'"
                  >
                    <div class="flex items-center gap-1.5 font-bold">
                      <AlertTriangle class="w-3.5 h-3.5 shrink-0" />
                      <span>{{ getItemPoDiscrepancy(item).text }}</span>
                    </div>
                    <div class="text-[11px] opacity-90 pl-5">
                      {{ getItemPoDiscrepancy(item).detail }}
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Loading State untuk Barang Perlu di Order -->
        <Card v-if="isHpoSyncing" class="border shadow-sm rounded-lg bg-white dark:bg-slate-800 border-l-4 border-l-amber-500 animate-pulse">
            <CardHeader class="pb-3 border-b border-gray-100 dark:border-slate-700">
                <div class="flex justify-between items-center">
                    <div class="flex items-center gap-3">
                        <Loader2 class="w-5 h-5 text-amber-600 animate-spin" />
                        <div>
                            <CardTitle class="text-lg font-bold text-gray-800 dark:text-white flex items-center gap-2">
                                Mengecek Status PO...
                            </CardTitle>
                            <CardDescription class="mt-1">
                                Sedang memeriksa Purchase Order dari Accurate
                            </CardDescription>
                        </div>
                    </div>
                </div>
            </CardHeader>
            <CardContent class="pt-4">
                <div class="space-y-3">
                    <div v-for="i in 3" :key="i" class="h-16 bg-gray-100 dark:bg-slate-700 rounded-lg animate-pulse"></div>
                </div>
            </CardContent>
        </Card>

        <!-- Actual Content setelah loading -->
        <Card v-else-if="itemsToPurchase.length > 0" class="border shadow-sm rounded-lg bg-white dark:bg-slate-800 border-l-4 border-l-red-500 animate-in slide-in-from-bottom-2 duration-500">
            <CardHeader class="pb-3 border-b border-gray-100 dark:border-slate-700 cursor-pointer hover:bg-gray-50 dark:hover:bg-slate-700/50 transition-colors select-none" @click="isPurchaseExpanded = !isPurchaseExpanded">
                <div class="flex justify-between items-center">
                    <div class="flex items-center gap-3">
                        <component :is="isPurchaseExpanded ? ChevronUp : ChevronDown" class="w-5 h-5 text-gray-500 transition-transform duration-200" />
                        <div>
                            <CardTitle class="text-lg font-bold text-gray-800 dark:text-white flex items-center gap-2">
                                <AlertTriangle class="w-5 h-5 text-red-500"/>
                                Barang Perlu di Order
                                <Badge class="bg-red-100 text-red-700 hover:bg-red-200 border-0">{{ itemsToPurchase.length }} Item</Badge>
                            </CardTitle>
                            <CardDescription class="mt-1" v-if="isPurchaseExpanded">
                                Daftar berikut adalah barang yang <b>belum dipesan atau kurang jumlahnya</b> berdasarkan catatan admin dan data PO Accurate.
                            </CardDescription>
                            <CardDescription class="mt-0" v-else>
                                Klik untuk melihat detail barang yang perlu dipesan.
                            </CardDescription>
                        </div>
                    </div>
                    <div class="flex items-center gap-2" @click.stop>
                        <Button variant="outline" size="sm"
                            :class="isAllPurchaseCopied ? 'border-green-500 text-green-600 bg-green-50 dark:bg-green-900/20' : 'border-gray-300 text-gray-600 hover:bg-gray-50 dark:hover:bg-slate-700'"
                            class="gap-1.5 text-xs transition-all duration-300"
                            @click.stop="copyAllPurchaseRows">
                            <component :is="isAllPurchaseCopied ? CheckCircle2 : Copy" class="w-3.5 h-3.5 transition-all"/>
                            {{ isAllPurchaseCopied ? 'Disalin!' : 'Copy Semua ke Excel' }}
                        </Button>
                        <Button variant="outline" size="sm" class="border-green-600 text-green-600 hover:bg-green-50 dark:hover:bg-green-900/20 gap-1.5 text-xs" @click="exportToExcel">
                            <Download class="w-3.5 h-3.5"/> Download Excel
                        </Button>
                    </div>
                </div>
            </CardHeader>
            <div v-show="isPurchaseExpanded" class="divide-y divide-gray-100 dark:divide-slate-700 transition-all duration-300">
                <div v-for="(item, idx) in itemsToPurchase" :key="idx"
                    class="flex items-center gap-4 px-5 py-3.5 hover:bg-gray-50 dark:hover:bg-slate-700/30 transition-colors group">
                    
                    <!-- Status type indicator bar -->
                    <div class="flex-shrink-0 flex flex-col items-center gap-1 w-24">
                        <div :class="getHpoEntries(item).length > 0 ? 'bg-orange-100 text-orange-700 border-orange-200' : 'bg-red-100 text-red-700 border-red-200'"
                            class="text-[9px] font-bold uppercase tracking-wide px-1.5 py-0.5 rounded border whitespace-nowrap text-center">
                            {{ getHpoEntries(item).length > 0 ? 'Kurang PO' : 'Belum Dipesan' }}
                        </div>
                    </div>

                    <!-- Code + Name -->
                    <div class="flex-1 min-w-0">
                        <div class="flex items-center gap-2 flex-wrap">
                            <span class="font-mono font-bold text-sm text-gray-800 dark:text-gray-100 tracking-wide">{{ item.code }}</span>
                            <button @click.stop="copyPartNumber(item.code)"
                                class="opacity-0 group-hover:opacity-100 transition-opacity p-0.5 rounded transition-colors"
                                :class="copiedPartNumber === item.code ? 'text-green-500' : 'text-gray-400 hover:text-red-500'"
                                title="Copy Part Number">
                                <component :is="copiedPartNumber === item.code ? CheckCircle2 : Copy" class="w-3 h-3"/>
                            </button>
                        </div>
                        <div class="text-xs text-gray-500 dark:text-gray-400 leading-snug mt-0.5 line-clamp-2">{{ item.name }}</div>
                    </div>

                    <!-- Stock -->
                    <div class="flex-shrink-0 text-center w-20">
                        <div class="text-[10px] font-semibold uppercase tracking-wide text-gray-400 mb-0.5">Stock</div>
                        <div class="text-sm font-bold" :class="item.parsed_stock_qty > 0 ? 'text-amber-600' : 'text-gray-400'">
                            {{ item.parsed_stock_qty || 0 }}
                        </div>
                    </div>

                    <!-- Order Suggestion -->
                    <div class="flex-shrink-0 text-center">
                        <div class="text-[10px] font-semibold uppercase tracking-wide text-gray-400 mb-0.5">Perlu Dipesan</div>
                        <Badge :class="getHpoEntries(item).length > 0 ? 'bg-orange-500 hover:bg-orange-600' : 'bg-red-600 hover:bg-red-700'" class="text-white text-sm font-bold px-3 py-0.5 min-w-[64px] justify-center">
                            {{ item.order_suggestion }} {{ item.unit }}
                        </Badge>
                    </div>

                    <!-- Copy row -->
                    <div class="flex-shrink-0">
                        <button
                            @click.stop="copyPurchaseRow(item)"
                            :class="copiedRowCode === item.code
                                ? 'text-green-600 border-green-400 bg-green-50 dark:bg-green-900/20 opacity-100'
                                : 'opacity-0 group-hover:opacity-100 text-gray-400 hover:text-red-600 border-gray-200 dark:border-slate-600 hover:border-red-400'"
                            class="transition-all duration-300 flex items-center gap-1 text-xs border rounded px-2 py-1 bg-white dark:bg-slate-800"
                            title="Copy baris ke clipboard (SKU | Deskripsi | Qty)">
                            <component :is="copiedRowCode === item.code ? CheckCircle2 : Copy" class="w-3 h-3"/>
                            {{ copiedRowCode === item.code ? 'Disalin!' : 'Baris' }}
                        </button>
                    </div>
                </div>
            </div>
        </Card>


        <div class="grid md:grid-cols-2 gap-6">
          <Card class="border shadow-sm rounded-lg bg-white dark:bg-slate-800 dark:border-slate-700">
            <CardHeader class="pb-3 border-b border-gray-100 dark:border-slate-700 px-6 py-4">
              <CardTitle class="text-sm font-bold text-gray-500 dark:text-gray-400 uppercase tracking-wide flex items-center gap-2">
                <FileText class="w-4 h-4"/> Riwayat Dokumen
                <Loader2 v-if="isHdoSyncing" class="w-4 h-4 animate-spin text-red-600" />
              </CardTitle>
            </CardHeader>
            <CardContent class="pt-4 px-6 pb-6">
              <!-- Loading State -->
              <div v-if="isHdoSyncing" class="space-y-3">
                <div v-for="i in 2" :key="i" class="h-20 bg-gray-100 dark:bg-slate-700 rounded-lg animate-pulse"></div>
                <p class="text-center text-sm text-gray-500 dark:text-gray-400 italic">Mengecek detail pengiriman dari Accurate...</p>
              </div>
              
              <!-- Actual Content -->
              <div v-else-if="groupedShipments.length || soDetail.invoices.length" class="space-y-3">
                
                <div v-for="doItem in groupedShipments" :key="doItem.no" class="flex flex-col bg-gray-50 dark:bg-slate-700/50 rounded-lg border border-gray-200 dark:border-slate-600 overflow-hidden transition-all duration-300">
                    <div class="flex justify-between items-center p-3 cursor-pointer hover:bg-gray-100 dark:hover:bg-slate-700" @click="expandedDocNo = expandedDocNo === doItem.no ? null : doItem.no">
                        <div class="flex items-center gap-3">
                            <div :class="doItem.type === 'HPO' ? 'text-green-600 dark:text-green-400' : 'text-red-600 dark:text-red-400'" class="bg-white dark:bg-slate-800 p-1.5 rounded border border-gray-200 dark:border-slate-600 shadow-sm">
                                <ShoppingCart v-if="doItem.type === 'HPO'" class="w-4 h-4"/>
                                <Truck v-else class="w-4 h-4"/>
                            </div>
                            <div>
                                <div class="text-sm font-bold text-gray-800 dark:text-white flex items-center gap-2">
                                    {{ doItem.no }}
                                    <span v-if="doItem.source === 'MANUAL'" class="text-[10px] bg-red-100 text-red-700 px-1.5 py-0.5 rounded border border-red-200">MANUAL</span>
                                    <span v-if="doItem.type === 'HPO'" class="text-[10px] bg-green-100 text-green-700 px-1.5 py-0.5 rounded border border-green-200">PO</span>
                                </div>
                                <div class="text-xs text-gray-500 dark:text-gray-400">{{ doItem.date }}</div>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <Badge variant="secondary" :class="doItem.type === 'HPO' ? 'bg-green-50 text-green-700 border-green-200' : 'bg-white dark:bg-slate-800 border-gray-200 dark:border-slate-600'">
                                {{ doItem.items.length }} Item
                            </Badge>
                            <component :is="expandedDocNo === doItem.no ? ChevronUp : ChevronDown" class="w-4 h-4 text-gray-400"/>
                        </div>
                    </div>
                    <div v-if="expandedDocNo === doItem.no" class="bg-white dark:bg-slate-800 border-t border-gray-200 dark:border-slate-600 p-0 animate-in slide-in-from-top-1 duration-200">
                         <div v-if="doItem.items && doItem.items.length > 0">
                             <table class="w-full text-left text-xs">
                                 <thead class="bg-gray-50 dark:bg-slate-900/50 text-gray-500 uppercase">
                                     <tr>
                                         <th class="px-4 py-2 font-bold">Produk</th>
                                         <th class="px-4 py-2 text-center font-bold">Qty</th>
                                     </tr>
                                 </thead>
                                 <tbody class="divide-y divide-gray-100 dark:divide-slate-700">
                                     <tr v-for="(i, idx) in doItem.items" :key="idx">
                                         <td class="px-4 py-2 text-gray-700 dark:text-gray-300">
                                             <div class="font-medium truncate max-w-[200px]">{{ i.name }}</div>
                                             <div class="text-[10px] text-gray-400 font-mono">{{ i.code }}</div>

                                         </td>
                                         <td class="px-4 py-2 text-center font-bold text-gray-800 dark:text-white">
                                             {{ i.qty_shipped }} {{ i.unit }}
                                         </td>
                                     </tr>
                                 </tbody>
                             </table>
                         </div>
                         <div v-else class="p-4 text-center text-gray-400 text-xs italic">
                             Item tidak terdeteksi secara otomatis.
                         </div>
                    </div>
                </div>

                <div v-for="inv in soDetail.invoices" :key="inv.no" class="flex justify-between items-center bg-gray-50 dark:bg-slate-700/50 p-3 rounded-lg border border-gray-200 dark:border-slate-600">
                  <div class="flex items-center gap-3"><div class="bg-white dark:bg-slate-800 p-1.5 rounded border border-gray-200 dark:border-slate-600 text-emerald-600 dark:text-emerald-400 shadow-sm"><FileText class="w-4 h-4"/></div><div><div class="text-sm font-bold text-gray-800 dark:text-white">{{ inv.no }}</div><div class="text-xs text-gray-500 dark:text-gray-400">{{ inv.date }}</div></div></div>
                  <Badge variant="secondary" class="bg-white dark:bg-slate-800 border-gray-200 dark:border-slate-600 text-gray-600 dark:text-gray-300">{{ inv.status }}</Badge>
                </div>
              </div>
              <div v-else class="text-center py-8 text-gray-400 dark:text-gray-500 text-sm border-2 border-dashed border-gray-200 dark:border-slate-700 rounded-lg">Belum ada pengiriman atau faktur tercatat.</div>
            </CardContent>
          </Card>
          <Card class="border shadow-sm rounded-lg bg-white dark:bg-slate-800 dark:border-slate-700">
            <CardContent class="p-6 space-y-6">
              <div><h4 class="text-xs font-bold text-gray-500 dark:text-gray-400 uppercase tracking-wide mb-3 flex items-center gap-2"><Info class="w-4 h-4"/> Catatan Sales Order</h4><div class="bg-amber-50 dark:bg-amber-900/10 p-4 rounded-lg border border-amber-100 dark:border-amber-800 text-sm text-amber-900 dark:text-amber-300 leading-relaxed whitespace-pre-line">{{ soDetail.notes || 'Tidak ada catatan tambahan.' }}</div></div>
              <Separator class="dark:bg-slate-700"/>
              <div><h4 class="text-xs font-bold text-gray-500 dark:text-gray-400 uppercase tracking-wide mb-3 flex items-center gap-2"><MapPin class="w-4 h-4"/> Alamat Pengiriman</h4><div class="text-sm text-gray-700 dark:text-gray-300 leading-relaxed pl-1">{{ soDetail.to_address || 'Alamat tidak tersedia.' }}</div></div>
            </CardContent>
          </Card>
        </div>

        <!-- ACTIVITY LOG SECTION -->
        <Card class="border shadow-sm rounded-lg bg-white dark:bg-slate-800 dark:border-slate-700 mt-6">
          <CardHeader class="pb-3 border-b border-slate-100 dark:border-slate-700">
            <CardTitle class="text-sm font-bold text-slate-700 dark:text-slate-300 uppercase tracking-wide flex items-center gap-2">
              <Clock class="w-4 h-4 text-slate-500"/> Activity Log
            </CardTitle>
            <CardDescription class="text-xs text-slate-500">Riwayat update item oleh user</CardDescription>
          </CardHeader>
          <CardContent class="p-4">
            <div v-if="activityLogs.length === 0" class="text-center py-6 text-slate-400 text-sm border-2 border-dashed border-slate-200 dark:border-slate-700 rounded-lg">
              Belum ada aktivitas tercatat.
            </div>
            <div v-else class="space-y-3 max-h-[400px] overflow-y-auto">
              <div 
                v-for="log in activityLogs" 
                :key="log.id" 
                class="flex items-start gap-3 p-3 bg-slate-50 dark:bg-slate-900/50 rounded-lg border border-slate-100 dark:border-slate-700"
              >
                <div class="flex-shrink-0 w-8 h-8 bg-red-100 dark:bg-red-900/30 rounded-full flex items-center justify-center">
                  <Edit class="w-4 h-4 text-red-600 dark:text-red-400"/>
                </div>
                <div class="flex-1 min-w-0">
                  <div class="flex items-center gap-2 flex-wrap">
                    <span class="text-xs font-bold text-slate-800 dark:text-slate-200">{{ log.user_email || 'Unknown' }}</span>
                    <Badge class="text-[10px] bg-slate-200 dark:bg-slate-700 text-slate-600 dark:text-slate-300">{{ log.status_name }}</Badge>
                  </div>
                  <p class="text-xs text-slate-600 dark:text-slate-400 mt-0.5">{{ log.action_detail || log.notes || 'Update status' }}</p>
                  <p class="text-[10px] text-slate-400 mt-1">
                    {{ new Date(log.created_at || log.event_date).toLocaleString('id-ID', { day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit' }) }}
                  </p>
                </div>
              </div>
            </div>
          </CardContent>
        </Card>

        <!-- FORUM DISKUSI & PROGRESS HSO SECTION -->
        <Card class="border shadow-sm rounded-lg bg-white dark:bg-slate-800 dark:border-slate-700 mt-6 overflow-visible">
          <CardHeader class="pb-3 border-b border-slate-100 dark:border-slate-700 bg-slate-50/60 dark:bg-slate-800/80">
            <div class="flex items-center justify-between">
              <div>
                <CardTitle class="text-sm sm:text-base font-bold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                  <MessageSquare class="w-4 h-4 sm:w-5 sm:h-5 text-red-600 dark:text-red-400"/>
                  Forum Diskusi & Progress Barang
                  <Badge variant="outline" class="ml-1.5 font-mono text-[11px] bg-red-50 text-red-600 border-red-200 dark:bg-red-950/40 dark:text-red-400 dark:border-red-800">
                    {{ filteredDiscussions.length }} Pesan
                  </Badge>
                </CardTitle>
                <CardDescription class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
                  Tanya-jawab, koordinasi kendala, dan update progress antar tim. Tag rekan (@mention) untuk kirim notifikasi.
                </CardDescription>
              </div>
            </div>
          </CardHeader>

          <CardContent class="p-4 sm:p-6 space-y-6">
            <!-- INPUT FORM BOX -->
            <div class="p-4 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50/70 dark:bg-slate-900/60 shadow-2xs space-y-3">
              <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2.5 pb-2 border-b border-slate-200/80 dark:border-slate-700">
                <div class="flex items-center gap-2 flex-wrap w-full sm:w-auto">
                  <span class="text-xs font-bold text-slate-600 dark:text-slate-400 shrink-0">Terkait Barang:</span>

                  <!-- Search Select Component for Terkait Barang -->
                  <div class="relative" ref="discussionItemSelectContainerRef">
                    <!-- Trigger Button -->
                    <button
                      type="button"
                      @click="toggleItemSelect"
                      class="h-8 px-2.5 text-xs font-semibold bg-white dark:bg-slate-800 border rounded-lg text-slate-800 dark:text-slate-200 outline-none flex items-center justify-between gap-2 min-w-[220px] max-w-[320px] shadow-2xs hover:border-slate-400 dark:hover:border-slate-500 transition-colors cursor-pointer"
                      :class="isDiscussionItemSelectOpen ? 'border-red-500 ring-2 ring-red-500/20' : 'border-slate-300 dark:border-slate-600'"
                    >
                      <div class="flex items-center gap-1.5 truncate">
                        <Package v-if="newDiscussion.item_code" class="w-3.5 h-3.5 text-red-600 dark:text-red-400 shrink-0" />
                        <Globe v-else class="w-3.5 h-3.5 text-blue-500 shrink-0" />
                        
                        <span v-if="!newDiscussion.item_code" class="truncate text-slate-700 dark:text-slate-300 font-medium">
                          Umum (Seluruh Pesanan HSO)
                        </span>
                        <span v-else class="truncate text-left">
                          <span class="font-mono font-bold text-red-600 dark:text-red-400">{{ selectedDiscussionItem?.code }}</span>
                          <span class="text-slate-500 dark:text-slate-400 font-normal ml-1" v-if="selectedDiscussionItem?.name">({{ selectedDiscussionItem.name }})</span>
                        </span>
                      </div>

                      <div class="flex items-center gap-1 shrink-0 ml-1">
                        <span
                          v-if="newDiscussion.item_code"
                          @click.stop="selectDiscussionItem('')"
                          title="Reset ke Umum"
                          class="p-0.5 rounded-full hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-400 hover:text-slate-600 cursor-pointer"
                        >
                          <X class="w-3 h-3" />
                        </span>
                        <ChevronDown class="w-3.5 h-3.5 text-slate-400 transition-transform" :class="{ 'rotate-180': isDiscussionItemSelectOpen }" />
                      </div>
                    </button>

                    <!-- Search Select Dropdown Panel -->
                    <div
                      v-if="isDiscussionItemSelectOpen"
                      class="absolute left-0 top-full mt-1.5 w-72 sm:w-96 max-w-[95vw] bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl shadow-xl z-40 p-2 space-y-1.5 animate-in fade-in duration-100"
                    >
                      <!-- Search Input inside Dropdown -->
                      <div class="relative">
                        <Search class="w-3.5 h-3.5 text-slate-400 absolute left-2.5 top-1/2 -translate-y-1/2" />
                        <input
                          ref="discussionItemSearchInputRef"
                          v-model="discussionItemSearchQuery"
                          type="text"
                          placeholder="Cari kode atau nama barang..."
                          class="w-full pl-8 pr-7 py-1.5 text-xs bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-lg outline-none focus:ring-1 focus:ring-red-500 text-slate-800 dark:text-slate-200 placeholder-slate-400 font-medium"
                        />
                        <button
                          v-if="discussionItemSearchQuery"
                          type="button"
                          @click="discussionItemSearchQuery = ''"
                          class="absolute right-2 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-xs p-0.5"
                        >
                          <X class="w-3 h-3" />
                        </button>
                      </div>

                      <!-- Items List -->
                      <div class="max-h-56 overflow-y-auto space-y-0.5 pr-1 text-left">
                        <!-- Option: Umum -->
                        <button
                          type="button"
                          @click="selectDiscussionItem('')"
                          class="w-full text-left px-2.5 py-1.5 rounded-lg text-xs flex items-center justify-between hover:bg-slate-100 dark:hover:bg-slate-700/60 transition-colors cursor-pointer"
                          :class="!newDiscussion.item_code ? 'bg-red-50 dark:bg-red-950/40 text-red-700 dark:text-red-300 font-semibold' : 'text-slate-700 dark:text-slate-300'"
                        >
                          <div class="flex items-center gap-2 truncate">
                            <Globe class="w-3.5 h-3.5 text-blue-500 shrink-0" />
                            <span class="truncate">Umum (Seluruh Pesanan HSO)</span>
                          </div>
                          <Check v-if="!newDiscussion.item_code" class="w-3.5 h-3.5 text-red-600 dark:text-red-400 shrink-0" />
                        </button>

                        <div class="border-t border-slate-100 dark:border-slate-700 my-1"></div>

                        <!-- Filtered Items -->
                        <button
                          type="button"
                          v-for="it in filteredDiscussionItems"
                          :key="it.code"
                          @click="selectDiscussionItem(it.code)"
                          class="w-full text-left px-2.5 py-2 rounded-lg text-xs flex items-center justify-between gap-2 hover:bg-slate-100 dark:hover:bg-slate-700/60 transition-colors group cursor-pointer"
                          :class="newDiscussion.item_code === it.code ? 'bg-red-50 dark:bg-red-950/40 text-red-700 dark:text-red-300 font-semibold' : 'text-slate-700 dark:text-slate-300'"
                        >
                          <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-1.5">
                              <Package class="w-3.5 h-3.5 text-slate-400 group-hover:text-red-500 shrink-0" />
                              <span class="font-mono font-bold text-xs truncate">{{ it.code }}</span>
                              <span v-if="it.qty_order" class="text-[10px] text-slate-400 font-normal shrink-0">({{ it.qty_order }} {{ it.unit || 'Pcs' }})</span>
                            </div>
                            <div v-if="it.name" class="text-[11px] text-slate-500 dark:text-slate-400 truncate mt-0.5 pl-5">
                              {{ it.name }}
                            </div>
                          </div>
                          <Check v-if="newDiscussion.item_code === it.code" class="w-3.5 h-3.5 text-red-600 dark:text-red-400 shrink-0" />
                        </button>

                        <div v-if="filteredDiscussionItems.length === 0" class="py-4 text-center text-xs text-slate-400">
                          Tidak ada barang yang cocok "{{ discussionItemSearchQuery }}"
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Kategori Selector Pills -->
                <div class="flex items-center gap-1.5 flex-wrap">
                  <button
                    type="button"
                    v-for="cat in discussionCategories"
                    :key="cat.value"
                    @click="newDiscussion.progress_status = cat.value"
                    class="px-2.5 py-1 text-xs font-bold rounded-lg border transition-all flex items-center gap-1 cursor-pointer"
                    :class="newDiscussion.progress_status === cat.value ? cat.activeClass : 'bg-white dark:bg-slate-800 text-slate-500 dark:text-slate-400 border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-700'"
                  >
                    <span>{{ cat.icon }}</span>
                    <span>{{ cat.label }}</span>
                  </button>
                </div>
              </div>

              <!-- Rich Text Editor Box with Toolbar -->
              <div class="relative">
                <div class="border border-slate-300 dark:border-slate-600 rounded-xl overflow-visible bg-white dark:bg-slate-800 shadow-2xs focus-within:ring-2 focus-within:ring-red-500/20 focus-within:border-red-500 transition-all">
                  <!-- Toolbar -->
                  <div class="flex items-center justify-between gap-1 p-2 bg-slate-50/90 dark:bg-slate-900/80 border-b border-slate-200 dark:border-slate-700 text-xs flex-wrap select-none">
                    <div class="flex items-center gap-0.5 sm:gap-1 flex-wrap">
                      <!-- Bold -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('bold')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 font-bold transition-colors cursor-pointer"
                        title="Tebal (Ctrl+B)"
                      >
                        <Bold class="w-3.5 h-3.5" />
                      </button>
                      <!-- Italic -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('italic')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 italic transition-colors cursor-pointer"
                        title="Miring (Ctrl+I)"
                      >
                        <Italic class="w-3.5 h-3.5" />
                      </button>
                      <!-- Underline -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('underline')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 underline transition-colors cursor-pointer"
                        title="Garis Bawah (Ctrl+U)"
                      >
                        <Underline class="w-3.5 h-3.5" />
                      </button>
                      <!-- Strikethrough -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('strikeThrough')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 line-through transition-colors cursor-pointer"
                        title="Coretan"
                      >
                        <Strikethrough class="w-3.5 h-3.5" />
                      </button>
                      <!-- Stabilo / Highlight -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="toggleHighlight"
                        class="p-1.5 rounded-lg hover:bg-amber-100 dark:hover:bg-amber-900/40 text-amber-600 dark:text-amber-400 transition-colors cursor-pointer"
                        title="Stabilo Kuning"
                      >
                        <Highlighter class="w-3.5 h-3.5" />
                      </button>

                      <div class="h-4 w-px bg-slate-200 dark:bg-slate-700 my-auto mx-1"></div>

                      <!-- Bullet List -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('insertUnorderedList')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 transition-colors cursor-pointer"
                        title="Daftar Poin (Bullet List)"
                      >
                        <List class="w-3.5 h-3.5" />
                      </button>
                      <!-- Numbered List -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('insertOrderedList')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 transition-colors cursor-pointer"
                        title="Daftar Angka (Numbered List)"
                      >
                        <ListOrdered class="w-3.5 h-3.5" />
                      </button>

                      <div class="h-4 w-px bg-slate-200 dark:bg-slate-700 my-auto mx-1"></div>

                      <!-- Quote -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('formatBlock', 'blockquote')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 transition-colors cursor-pointer"
                        title="Kutipan (Quote)"
                      >
                        <Quote class="w-3.5 h-3.5" />
                      </button>
                      <!-- Code Block -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('formatBlock', 'pre')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 font-mono transition-colors cursor-pointer"
                        title="Blok Kode / Catatan Teknis"
                      >
                        <Code class="w-3.5 h-3.5" />
                      </button>

                      <div class="h-4 w-px bg-slate-200 dark:bg-slate-700 my-auto mx-1"></div>

                      <!-- Link -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="insertLink"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 transition-colors cursor-pointer"
                        title="Sisipkan Link URL"
                      >
                        <LinkIcon class="w-3.5 h-3.5" />
                      </button>
                      <!-- Eraser -->
                      <button
                        type="button"
                        @mousedown.prevent
                        @click="execFormat('removeFormat')"
                        class="p-1.5 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 text-rose-500 hover:text-rose-600 transition-colors cursor-pointer"
                        title="Hapus Format Teks"
                      >
                        <Eraser class="w-3.5 h-3.5" />
                      </button>
                    </div>

                    <!-- Quick Mention inside Toolbar -->
                    <button
                      type="button"
                      @mousedown.prevent
                      @click="triggerMentionFromButton"
                      class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-xs font-semibold bg-blue-50 dark:bg-blue-950/40 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800 hover:bg-blue-100 transition-colors cursor-pointer shadow-2xs shrink-0"
                    >
                      <AtSign class="w-3.5 h-3.5 text-blue-500" />
                      <span>Tag Rekan</span>
                    </button>
                  </div>

                  <!-- Contenteditable Area -->
                  <div
                    ref="editorRef"
                    contenteditable="true"
                    @input="handleEditorInput"
                    @keyup="handleEditorInput"
                    @keydown="handleEditorKeydown"
                    @paste="handleEditorInputNextTick"
                    @cut="handleEditorInputNextTick"
                    class="rich-editor-content p-3.5 min-h-[110px] max-h-[260px] overflow-y-auto text-sm text-slate-900 dark:text-slate-100 focus:outline-none leading-relaxed"
                    data-placeholder="Tulis pertanyaan, update progress barang, kendala, atau ketik @ untuk langsung mention rekan tim..."
                  ></div>
                </div>

                <!-- INLINE @ MENTION AUTOCOMPLETE POPUP (Downwards, NEVER cut off) -->
                <div
                  v-if="showInlineMention"
                  ref="inlineMentionRef"
                  class="absolute left-0 top-full mt-2 w-80 sm:w-96 max-w-[calc(100vw-3rem)] bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl shadow-2xl z-50 p-2 space-y-1 animate-in fade-in zoom-in-95 duration-100 text-left"
                >
                  <div class="flex items-center justify-between px-2.5 py-1.5 border-b border-slate-100 dark:border-slate-700 text-[10px] font-bold text-slate-400 uppercase tracking-wider">
                    <span class="flex items-center gap-1.5">
                      <AtSign class="w-3.5 h-3.5 text-blue-500" />
                      Pilih Rekan Tim (@mention):
                    </span>
                    <span v-if="mentionSearchQuery" class="text-blue-600 dark:text-blue-400 font-mono font-bold">"{{ mentionSearchQuery }}"</span>
                  </div>

                  <div class="max-h-52 overflow-y-auto space-y-0.5 pr-0.5">
                    <button
                      type="button"
                      v-for="(user, idx) in filteredMentionUsers"
                      :key="user.id || user.email"
                      @click="selectMentionUser(user)"
                      @mouseenter="activeMentionIndex = idx"
                      class="w-full text-left px-2.5 py-2 rounded-lg text-xs flex items-center justify-between gap-2 transition-colors cursor-pointer"
                      :class="activeMentionIndex === idx ? 'bg-blue-50 dark:bg-blue-900/40 text-blue-900 dark:text-blue-100 ring-1 ring-blue-300 dark:ring-blue-700' : 'hover:bg-slate-50 dark:hover:bg-slate-700/50 text-slate-700 dark:text-slate-300'"
                    >
                      <div class="flex items-center gap-2.5 min-w-0">
                        <div class="w-7 h-7 rounded-full bg-blue-100 dark:bg-blue-950 text-blue-600 dark:text-blue-300 font-bold text-[11px] flex items-center justify-center shrink-0 shadow-2xs">
                          {{ user.name.slice(0, 2).toUpperCase() }}
                        </div>
                        <div class="min-w-0">
                          <div class="font-bold text-xs truncate text-slate-900 dark:text-slate-100">{{ user.name }}</div>
                          <div class="text-[10px] text-slate-400 truncate">{{ user.email }}</div>
                        </div>
                      </div>
                      <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-700 text-slate-600 dark:text-slate-300 shrink-0">
                        {{ user.role || 'Team' }}
                      </span>
                    </button>

                    <div v-if="filteredMentionUsers.length === 0" class="py-4 text-center text-xs text-slate-400">
                      Tidak ada rekan dengan nama "{{ mentionSearchQuery }}"
                    </div>
                  </div>

                  <div class="text-[9px] text-slate-400 px-2.5 pt-1.5 border-t border-slate-100 dark:border-slate-700 flex items-center justify-between">
                    <span>Tekan ↑↓ untuk navigasi, Enter/Tab untuk memilih</span>
                    <span>Esc untuk batal</span>
                  </div>
                </div>
              </div>

              <!-- Tagged Users list & Action Bar -->
              <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 pt-1">
                <!-- Tag Rekan Tim Popover / Autocomplete -->
                <div class="relative flex items-center gap-2 flex-wrap" ref="mentionPickerContainerRef">
                  <button
                    type="button"
                    @click="triggerMentionFromButton"
                    class="px-2.5 py-1.5 text-xs font-semibold rounded-lg border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700 transition-colors flex items-center gap-1.5 shadow-2xs cursor-pointer"
                  >
                    <AtSign class="w-3.5 h-3.5 text-blue-500"/>
                    <span>Tag Rekan (@mention)</span>
                  </button>

                  <!-- Active Tagged Pills -->
                  <div v-if="newDiscussion.tagged_emails.length > 0" class="flex items-center gap-1.5 flex-wrap">
                    <span 
                      v-for="email in newDiscussion.tagged_emails" 
                      :key="email"
                      class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-blue-50 dark:bg-blue-950/40 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800 shadow-2xs"
                    >
                      @{{ formatUserName(email) }}
                      <button type="button" @click="removeTaggedEmail(email)" class="hover:text-red-500 ml-0.5 cursor-pointer">×</button>
                    </span>
                  </div>

                  <!-- Mention Picker Dropdown (Alternate manual picker) -->
                  <div 
                    v-if="showMentionPicker"
                    class="absolute left-0 top-full mt-2 w-64 max-h-60 overflow-y-auto bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl shadow-xl z-40 p-2 space-y-1 text-left"
                  >
                    <div class="text-[10px] font-bold uppercase text-slate-400 px-2 py-1">Pilih Rekan Tim:</div>
                    <button
                      type="button"
                      v-for="user in teamUsers"
                      :key="user.id"
                      @click="addTaggedUser(user.email)"
                      class="w-full text-left px-2.5 py-1.5 text-xs rounded-lg hover:bg-blue-50 dark:hover:bg-blue-900/30 text-slate-700 dark:text-slate-200 flex items-center justify-between group transition-colors cursor-pointer"
                    >
                      <div class="truncate">
                        <div class="font-bold truncate">{{ user.name }}</div>
                        <div class="text-[10px] text-slate-400 truncate">{{ user.email }}</div>
                      </div>
                      <Check v-if="newDiscussion.tagged_emails.includes(user.email)" class="w-3.5 h-3.5 text-blue-600 shrink-0"/>
                    </button>
                  </div>
                </div>

                <!-- Send Button -->
                <Button 
                  type="button" 
                  @click="submitDiscussion"
                  :disabled="isPostingDiscussion || isEditorEmpty"
                  class="px-5 py-2 text-xs font-bold bg-red-600 hover:bg-red-700 text-white rounded-lg flex items-center gap-1.5 shadow-sm transition-all disabled:opacity-50 cursor-pointer w-full sm:w-auto justify-center"
                >
                  <Loader2 v-if="isPostingDiscussion" class="w-3.5 h-3.5 animate-spin" />
                  <Send v-else class="w-3.5 h-3.5" />
                  <span>Kirim Diskusi</span>
                </Button>
              </div>
            </div>

            <!-- DISCUSSION FEED LIST -->
            <div v-if="isLoadingDiscussions && filteredDiscussions.length === 0" class="py-10 text-center">
              <Loader2 class="w-6 h-6 animate-spin text-red-600 mx-auto mb-2"/>
              <span class="text-xs text-slate-400 font-medium">Memuat diskusi...</span>
            </div>

            <div v-else-if="filteredDiscussions.length === 0" class="py-12 text-center border-2 border-dashed border-slate-200 dark:border-slate-700 rounded-xl">
              <MessageCircle class="w-10 h-10 text-slate-300 dark:text-slate-600 mx-auto mb-2.5"/>
              <p class="text-sm font-bold text-slate-700 dark:text-slate-300">Belum ada diskusi untuk pesanan ini</p>
              <p class="text-xs text-slate-400 mt-1">Mulai diskusi pertama dengan mengetik pesan di atas.</p>
            </div>

            <div v-else class="space-y-4">
              <div 
                v-for="d in filteredDiscussions" 
                :key="d.id"
                class="rounded-xl border border-slate-200/90 dark:border-slate-700 bg-white dark:bg-slate-900 shadow-2xs hover:shadow-xs transition-all overflow-hidden"
              >
                <!-- TOP LEVEL / PEMBAHASAN -->
                <div class="p-4 sm:p-5">
                  <div class="flex items-start justify-between gap-3">
                    <div class="flex items-start gap-3 min-w-0">
                      <!-- Avatar -->
                      <div class="w-9 h-9 rounded-full bg-gradient-to-tr from-slate-700 to-slate-900 dark:from-red-600 dark:to-red-800 text-white flex items-center justify-center font-bold text-xs uppercase shadow-xs shrink-0 ring-2 ring-slate-100 dark:ring-slate-800">
                        {{ (d.user_name || d.user_email || 'U').charAt(0) }}
                      </div>
                      
                      <div class="min-w-0">
                        <div class="flex items-center gap-2 flex-wrap">
                          <span class="text-xs sm:text-sm font-bold text-slate-900 dark:text-slate-100 font-sans">
                            {{ d.user_name || d.user_email?.split('@')[0] }}
                          </span>
                          <span class="text-[11px] text-slate-400 font-mono">
                            {{ d.user_email }}
                          </span>
                          <span class="text-[11px] text-slate-400">·</span>
                          <span class="text-[11px] text-slate-400" :title="d.created_at">
                            {{ formatDiscussionDate(d.created_at) }}
                          </span>
                        </div>

                        <!-- Badges Row: Category & Tagged Item -->
                        <div class="flex items-center gap-1.5 mt-1.5 flex-wrap">
                          <!-- Category Badge -->
                          <span 
                            class="px-2 py-0.5 rounded-md text-[10px] font-bold border"
                            :class="getCategoryStyle(d.progress_status)"
                          >
                            {{ getCategoryLabel(d.progress_status) }}
                          </span>

                          <!-- Tagged Item Badge -->
                          <button 
                            v-if="d.item_code"
                            type="button"
                            @click="scrollToItem(d.item_code)"
                            class="inline-flex items-center gap-1 px-2 py-0.5 rounded-md text-[10px] font-bold bg-amber-50 dark:bg-amber-950/40 text-amber-700 dark:text-amber-300 border border-amber-200 dark:border-amber-800 hover:bg-amber-100 transition-colors cursor-pointer"
                            :title="`Klik untuk melihat item ${d.item_code} di tabel atas`"
                          >
                            <Package class="w-3 h-3 text-amber-600 dark:text-amber-400"/>
                            <span class="font-mono">{{ d.item_code }}</span>
                            <span v-if="d.item_name" class="font-sans font-normal truncate max-w-[180px]">({{ d.item_name }})</span>
                            <CornerDownRight class="w-2.5 h-2.5 opacity-60"/>
                          </button>
                        </div>
                      </div>
                    </div>

                    <!-- Delete button for discussion author or admin -->
                    <div class="flex items-center gap-1 shrink-0">
                      <button
                        v-if="canDeleteDiscussion(d)"
                        type="button"
                        @click="deleteDiscussion(d, false)"
                        :disabled="isDeletingDiscussion[d.id]"
                        class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/40 transition-colors cursor-pointer"
                        title="Hapus pembahasan ini"
                      >
                        <Loader2 v-if="isDeletingDiscussion[d.id]" class="w-3.5 h-3.5 animate-spin text-rose-500" />
                        <Trash2 v-else class="w-3.5 h-3.5" />
                      </button>
                    </div>
                  </div>

                  <!-- Message Text -->
                  <div class="mt-3.5 pl-0 sm:pl-12 text-sm text-slate-800 dark:text-slate-200 leading-relaxed font-sans">
                    <span v-html="formatDiscussionMessage(d.message)"></span>
                  </div>

                  <!-- Action Bar (Reply Button & Counter) -->
                  <div class="mt-3 pl-0 sm:pl-12 pt-2 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between gap-2 flex-wrap">
                    <div class="flex items-center gap-2">
                      <button
                        type="button"
                        @click="toggleReplyForm(d.id)"
                        class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-300 hover:text-red-600 hover:bg-red-50 dark:hover:bg-red-950/40 border border-slate-200 dark:border-slate-700 transition-all cursor-pointer shadow-2xs"
                      >
                        <Reply class="w-3.5 h-3.5 text-red-600 dark:text-red-400" />
                        <span>Balas</span>
                      </button>

                      <span v-if="d.replies && d.replies.length > 0" class="text-xs font-semibold text-slate-500 dark:text-slate-400 flex items-center gap-1">
                        <MessageSquare class="w-3.5 h-3.5 text-slate-400" />
                        {{ d.replies.length }} Balasan
                      </span>
                    </div>
                  </div>
                </div>

                <!-- THREADED REPLIES & REPLY FORM -->
                <div v-if="(d.replies && d.replies.length > 0) || activeReplyId === d.id" class="bg-slate-50/70 dark:bg-slate-950/40 border-t border-slate-100 dark:border-slate-800 p-4 sm:p-5 space-y-3">
                  <!-- List of Replies -->
                  <div v-if="d.replies && d.replies.length > 0" class="space-y-2.5">
                    <div 
                      v-for="rep in d.replies" 
                      :key="rep.id"
                      class="p-3 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 shadow-2xs transition-all flex items-start justify-between gap-3"
                    >
                      <div class="flex items-start gap-2.5 min-w-0">
                        <!-- Reply Avatar -->
                        <div class="w-7 h-7 rounded-full bg-gradient-to-tr from-slate-600 to-slate-800 text-white flex items-center justify-center font-bold text-[10px] uppercase shadow-2xs shrink-0 mt-0.5">
                          {{ (rep.user_name || rep.user_email || 'U').charAt(0) }}
                        </div>

                        <div class="min-w-0">
                          <div class="flex items-center gap-2 flex-wrap">
                            <span class="text-xs font-bold text-slate-900 dark:text-slate-100 font-sans">
                              {{ rep.user_name || rep.user_email?.split('@')[0] }}
                            </span>
                            <span class="text-[10px] text-slate-400 font-mono">
                              {{ rep.user_email }}
                            </span>
                            <span class="text-[10px] text-slate-400">·</span>
                            <span class="text-[10px] text-slate-400" :title="rep.created_at">
                              {{ formatDiscussionDate(rep.created_at) }}
                            </span>
                          </div>

                          <div class="mt-1 text-xs sm:text-sm text-slate-800 dark:text-slate-200 leading-relaxed font-sans">
                            <span v-html="formatDiscussionMessage(rep.message)"></span>
                          </div>
                        </div>
                      </div>

                      <!-- Reply Delete Button -->
                      <button
                        v-if="canDeleteDiscussion(rep)"
                        type="button"
                        @click="deleteDiscussion(rep, true)"
                        :disabled="isDeletingDiscussion[rep.id]"
                        class="p-1 rounded-md text-slate-300 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/40 transition-colors cursor-pointer shrink-0"
                        title="Hapus komentar balasan ini"
                      >
                        <Loader2 v-if="isDeletingDiscussion[rep.id]" class="w-3 h-3 animate-spin text-rose-500" />
                        <Trash2 v-else class="w-3 h-3" />
                      </button>
                    </div>
                  </div>

                  <!-- INLINE REPLY INPUT FORM -->
                  <div v-if="activeReplyId === d.id" class="p-3 rounded-xl bg-white dark:bg-slate-900 border border-red-200 dark:border-red-900/60 shadow-xs space-y-2 mt-2">
                    <div class="text-[11px] font-bold text-slate-600 dark:text-slate-400 flex items-center justify-between">
                      <span class="flex items-center gap-1.5">
                        <Reply class="w-3 h-3 text-red-600" />
                        Balas untuk {{ d.user_name || d.user_email?.split('@')[0] }}:
                      </span>
                      <button 
                        type="button" 
                        @click="activeReplyId = null"
                        class="text-slate-400 hover:text-slate-600 text-xs cursor-pointer font-normal"
                      >
                        Batal
                      </button>
                    </div>

                    <textarea
                      v-model="replyTexts[d.id]"
                      rows="2"
                      :placeholder="`Tulis tanggapan atau balasan untuk diskusi ini... (ketik @ untuk mention)`"
                      class="w-full text-xs p-2.5 rounded-lg border border-slate-200 dark:border-slate-700 bg-slate-50/50 dark:bg-slate-800 focus:outline-none focus:ring-1 focus:ring-red-500 text-slate-900 dark:text-slate-100 resize-y"
                    ></textarea>

                    <div class="flex items-center justify-between gap-2 flex-wrap pt-1">
                      <!-- Quick Tag Helper -->
                      <div class="relative">
                        <button
                          type="button"
                          @click="replyMentionPicker[d.id] = !replyMentionPicker[d.id]"
                          class="inline-flex items-center gap-1 px-2 py-1 rounded text-[11px] font-medium bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 cursor-pointer"
                        >
                          <AtSign class="w-3 h-3 text-blue-500" />
                          <span>Tag Rekan</span>
                        </button>

                        <div 
                          v-if="replyMentionPicker[d.id]" 
                          class="absolute left-0 bottom-full mb-1 w-56 max-h-48 overflow-y-auto bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-lg shadow-xl z-50 p-1.5 space-y-0.5 text-left"
                        >
                          <button
                            v-for="u in teamUsers"
                            :key="u.email"
                            type="button"
                            @click="addReplyMention(d.id, u.email)"
                            class="w-full text-left px-2 py-1 text-xs rounded hover:bg-blue-50 dark:hover:bg-blue-900/40 flex items-center justify-between cursor-pointer truncate"
                          >
                            <span class="font-bold truncate text-slate-800 dark:text-slate-200">{{ u.name }}</span>
                            <span class="text-[10px] text-slate-400 font-mono">{{ u.email.split('@')[0] }}</span>
                          </button>
                        </div>
                      </div>

                      <div class="flex items-center gap-1.5">
                        <Button
                          type="button"
                          variant="ghost"
                          size="sm"
                          @click="activeReplyId = null"
                          class="h-7 px-2.5 text-xs text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 cursor-pointer"
                        >
                          Batal
                        </Button>

                        <Button
                          type="button"
                          size="sm"
                          @click="submitReply(d)"
                          :disabled="!replyTexts[d.id]?.trim() || replySubmitting[d.id]"
                          class="h-7 px-3 text-xs font-bold bg-red-600 hover:bg-red-700 text-white rounded-md flex items-center gap-1 cursor-pointer disabled:opacity-50"
                        >
                          <Loader2 v-if="replySubmitting[d.id]" class="w-3 h-3 animate-spin" />
                          <Send v-else class="w-3 h-3" />
                          <span>Kirim Balasan</span>
                        </Button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </CardContent>
        </Card>




      <Sheet :open="isModalOpen" @update:open="isModalOpen = $event">
        <SheetContent side="right" class="w-full sm:w-[800px] sm:max-w-[800px] p-0 overflow-y-auto">
          <SheetHeader class="p-6 pb-4 border-b border-gray-200 dark:border-gray-700">
            <SheetTitle class="text-2xl font-bold">
              {{ isBulkMode ? `Update (${selectedItemCodes.length}) Item` : 'Update Status Logistics' }}
            </SheetTitle>
          </SheetHeader>

          <div class="p-6 space-y-6">
              <!-- Item Info -->
              <div class="bg-gray-50 dark:bg-gray-800 p-4 rounded-lg border border-gray-200 dark:border-gray-700">
                  <div v-if="!isBulkMode" class="w-full flex justify-between items-start mb-3">
                      <span class="font-bold text-sm text-gray-900 dark:text-white truncate max-w-[400px]">{{ selectedItem?.name }}</span>
                      <span class="text-xs font-mono text-gray-500">{{ selectedItem?.code }}</span>
                  </div>
                  <div v-else class="w-full mb-3"><p class="font-bold text-sm text-gray-900 dark:text-white">Mass Update</p></div>
                  
                  <!-- STATUS OTOMATIS - FULL WIDTH -->
                  <div v-if="selectedItem && !isBulkMode" class="p-5 rounded-lg" :class="hpoMapping[selectedItem.code] ? 'bg-green-50 dark:bg-green-900/20 border-2 border-green-300' : selectedItem.qty_to_order > 0 ? 'bg-red-50 dark:bg-red-900/20 border-2 border-red-300' : 'bg-red-50 dark:bg-red-900/20 border-2 border-red-300'">
                      <!-- Jika ada HPO - BIGGER TEXT -->
                      <div v-if="hpoMapping[selectedItem.code]" class="flex items-center gap-3">
                          <CheckCircle2 class="w-7 h-7 text-green-600 shrink-0" />
                          <div class="flex-1 min-w-0">
                              <p class="text-xs font-bold text-green-700 dark:text-green-400 uppercase tracking-wider mb-1">
                                Purchase Order Terikat ({{ hpoMapping[selectedItem.code].split(',').map(s => s.trim()).filter(s => s && !isInvalidPo(s)).length }})
                              </p>
                              <div class="flex flex-wrap gap-2">
                                <span 
                                  v-for="hpoNum in hpoMapping[selectedItem.code].split(',').map(s => s.trim()).filter(s => s && !isInvalidPo(s))" 
                                  :key="hpoNum"
                                  class="text-lg font-mono font-bold text-green-800 dark:text-green-200 bg-white/80 dark:bg-green-950/60 px-2.5 py-0.5 rounded-lg border border-green-300 dark:border-green-800 shadow-2xs"
                                >
                                  {{ hpoNum }}
                                </span>
                              </div>
                          </div>
                      </div>
                      <!-- Jika perlu PO tapi belum ada -->
                      <div v-else-if="selectedItem.qty_to_order > 0" class="flex items-center gap-2">
                          <AlertCircle class="w-5 h-5 text-red-600" />
                          <div>
                              <p class="text-xs font-bold text-red-700">BUTUH PO</p>
                              <p class="text-sm text-red-600">Pesanan sudah {{ getDaysSinceOrder() }} hari belum ada PO</p>
                          </div>
                      </div>
                      <!-- Jika ada stock, siap dikirim -->
                      <div v-else class="flex items-center gap-2">
                          <Hourglass class="w-5 h-5 text-red-600" />
                          <div>
                              <p class="text-xs font-bold text-red-700">SIAP DIKIRIM</p>
                              <p class="text-sm text-red-600">Stok tersedia, siap kirim</p>
                          </div>
                      </div>
                  </div>
                  
                  <div v-if="selectedItem" class="grid grid-cols-2 gap-2 mt-3">
                      <div class="bg-emerald-50 dark:bg-emerald-900/20 p-2 border border-emerald-100 dark:border-emerald-800 rounded">
                          <p class="text-[10px] uppercase font-bold text-emerald-600">Sudah Dikirim</p>
                          <p class="text-lg font-bold text-emerald-800 dark:text-emerald-300">{{ selectedItem.qty_shipped }} <span class="text-[10px] text-gray-400">Unit</span></p>
                      </div>
                      <div class="bg-red-50 dark:bg-red-900/20 p-2 border border-red-100 dark:border-red-800 rounded">
                          <p class="text-[10px] uppercase font-bold text-red-600">Sisa Kirim</p>
                          <p class="text-lg font-bold text-red-800 dark:text-red-300">{{ selectedItem.qty_remaining }} <span class="text-[10px] text-gray-400">Unit</span></p>
                      </div>
                  </div>
              </div>
              
              <!-- ========== CONDITIONAL CONTENT BASED ON HPO ========== -->
              <div v-if="selectedItem" class="space-y-6">
                 <div v-for="(statusData, hpoKey) in formStatus.hpoStatuses" :key="hpoKey" class="border-2 border-gray-100 dark:border-gray-800 rounded-xl p-4">
                     
                     <!-- JIKA JELAS-JELAS BELUM ADA HPO TAPI PERLU PO (hpoKey === 'default' && qty_to_order > 0) -->
                     <div v-if="hpoKey === 'default' && selectedItem.qty_to_order > 0">
                         <!-- Peringatan Belum Ada PO -->
                         <div class="bg-red-50 dark:bg-red-900/20 p-4 rounded-lg border-2 border-red-300 dark:border-red-700 flex items-start gap-3">
                             <div class="bg-red-100 dark:bg-red-800 p-2 rounded-full">
                                 <AlertTriangle class="w-6 h-6 text-red-600 dark:text-red-400" />
                             </div>
                             <div class="flex-1">
                                 <p class="text-base font-bold text-red-700 dark:text-red-300 mb-1">BELUM ADA PURCHASE ORDER</p>
                                 <p class="text-sm text-red-600 dark:text-red-400">Segera lakukan Pembelian Produk. Status logistics hanya bisa diupdate setelah PO dibuat.</p>
                                 <p class="text-xs text-red-500 dark:text-red-500 mt-2 font-mono">Pesanan sudah {{ getDaysSinceOrder() }} hari</p>
                             </div>
                         </div>
                         
                         <!-- Admin Notes Only -->
                         <div class="mt-4">
                             <label class="text-sm font-bold text-gray-700 dark:text-gray-300 mb-2 block">Keterangan Admin (Internal)</label>
                             <textarea v-model="statusData.admin_notes" rows="4" class="w-full bg-white dark:bg-gray-800 border-2 border-gray-300 dark:border-gray-600 p-3 text-sm focus:ring-2 ring-red-500 dark:ring-red-400 outline-none rounded placeholder-gray-400" placeholder="Tulis catatan internal tentang status pembelian..."></textarea>
                         </div>
                     </div>
                     
                     <!-- JIKA ITEM READY (Stock Ada, Tidak Perlu PO) -->
                     <div v-else-if="hpoKey === 'default' && selectedItem.qty_to_order === 0">
                         <div class="bg-red-50 dark:bg-red-900/20 p-4 rounded-lg border-2 border-red-200 dark:border-red-800 flex items-start gap-3 mb-4">
                             <div class="bg-white dark:bg-slate-800 p-2 rounded-full shadow-sm">
                                 <CheckCircle2 class="w-6 h-6 text-red-600"/>
                             </div>
                             <div>
                                 <p class="text-base font-bold text-red-800 dark:text-red-300">Barang Ready / Siap Kirim</p>
                                 <p class="text-sm text-red-600 dark:text-red-400 mt-1">Stok tersedia. Silakan update keterangan atau Hold jika ditunda.</p>
                             </div>
                         </div>
      
                         <!-- Admin Notes -->
                         <div class="mb-4">
                             <label class="text-sm font-bold text-gray-700 dark:text-gray-300 mb-2 block">Keterangan Admin (Internal)</label>
                             <textarea v-model="statusData.admin_notes" rows="3" class="w-full bg-white dark:bg-gray-800 border-2 border-gray-300 dark:border-gray-600 p-3 text-sm focus:ring-2 ring-red-500 outline-none rounded placeholder-gray-400" placeholder="Tulis catatan internal di sini..."></textarea>
                             
                             <!-- Quick Text Button -->
                             <div class="mt-2 flex gap-2">
                                 <button 
                                     type="button"
                                     @click="() => { const holdText = 'Hold by Customer'; if (!statusData.admin_notes.includes(holdText)) { statusData.admin_notes = statusData.admin_notes ? `${holdText}\n${statusData.admin_notes}` : holdText } }"
                                     class="px-3 py-1.5 text-xs font-bold bg-amber-100 hover:bg-amber-200 dark:bg-amber-900/30 dark:hover:bg-amber-900/50 text-amber-700 dark:text-amber-300 rounded border border-amber-300 dark:border-amber-700 transition-colors flex items-center gap-1.5"
                                 >
                                     <Clock class="w-3 h-3" />
                                     Hold by Customer
                                 </button>
                             </div>
                         </div>
                     </div>
                     
                     <!-- JIKA SUDAH ADA HPO -->
                     <div v-else>
                         <!-- HPO Info Box - BIGGER -->
                         <div class="bg-green-50 dark:bg-green-900/20 p-5 rounded-lg border-2 border-green-300 dark:border-green-700 mb-4">
                             <div class="flex items-center gap-3 mb-2">
                                 <ShoppingCart class="w-7 h-7 text-green-600 dark:text-green-400" />
                                 <span class="text-base font-bold text-green-700 dark:text-green-300">PURCHASE ORDER</span>
                             </div>
                             <p class="text-2xl font-mono font-bold text-green-800 dark:text-green-200">{{ hpoKey }}</p>
                         </div>
                         
                         <!-- Status Tree Selection - BIGGER TEXT -->
                         <div>
                             <label class="text-base font-bold text-gray-700 dark:text-gray-300 mb-3 block">STATUS LOGISTICS</label>
                             
                             <div class="bg-white dark:bg-gray-800 border-2 border-gray-300 dark:border-gray-600 rounded-lg p-4 space-y-3">
                                 <!-- Ex-Works -->
                                 <div class="border-l-4 pl-3 transition-all" :class="statusData.status === 'Follow up with our forwarder' ? 'border-red-600 bg-red-50 dark:bg-red-900/20' : 'border-gray-300'">
                                     <div class="cursor-pointer py-2" @click="statusData.status = 'Follow up with our forwarder'; if (!statusData.exwork_date) statusData.exwork_date = new Date().toISOString().split('T')[0]">
                                         <div class="flex items-center gap-3 mb-2">
                                             <div class="w-3 h-3 rounded-full" :class="statusData.status === 'Follow up with our forwarder' ? 'bg-red-600' : 'bg-gray-300'"></div>
                                             <span class="text-base font-medium" :class="statusData.status === 'Follow up with our forwarder' ? 'text-red-700 dark:text-red-300 font-bold' : 'text-gray-600 dark:text-gray-400'">Barang Ready (Ex-Works)</span>
                                         </div>
                                         <div class="ml-6">
                                             <label class="text-xs text-gray-500 dark:text-gray-400 block mb-1">Tanggal Ex-Work:</label>
                                             <input v-model="statusData.exwork_date" type="date" class="w-full px-3 py-1.5 text-sm border-2 border-gray-300 rounded bg-white dark:bg-gray-800 text-gray-800 dark:text-gray-200 focus:ring-2 ring-red-500 outline-none" @click.stop />
                                         </div>
                                     </div>
                                 </div>
                                 
                                 <!-- ETA Port JKT -->
                                 <div class="border-l-4 pl-3 transition-all" :class="statusData.status === 'ETA Port JKT' ? 'border-red-600 bg-red-50 dark:bg-red-900/20' : 'border-gray-300'">
                                     <div class="cursor-pointer py-2" @click="statusData.status = 'ETA Port JKT'; if (!statusData.eta_date) statusData.eta_date = new Date().toISOString().split('T')[0]">
                                         <div class="flex items-center gap-3 mb-2">
                                             <div class="w-3 h-3 rounded-full" :class="statusData.status === 'ETA Port JKT' ? 'bg-red-600' : 'bg-gray-300'"></div>
                                             <span class="text-base font-medium" :class="statusData.status === 'ETA Port JKT' ? 'text-red-700 dark:text-red-300 font-bold' : 'text-gray-600 dark:text-gray-400'">Sedang Transit (ETA JKT)</span>
                                         </div>
                                         <div class="ml-6">
                                             <label class="text-xs text-gray-500 dark:text-gray-400 block mb-1">Tanggal ETA Port:</label>
                                             <input v-model="statusData.eta_date" type="date" class="w-full px-3 py-1.5 text-sm border-2 border-gray-300 rounded bg-white dark:bg-gray-800 text-gray-800 dark:text-gray-200 focus:ring-2 ring-red-500 outline-none" @click.stop />
                                         </div>
                                     </div>
                                 </div>
                                 
                                 <!-- Tiba Dunex -->
                                 <div class="border-l-4 pl-3 transition-all" :class="statusData.status === 'Already in siemens Warehouse' ? 'border-red-600 bg-red-50 dark:bg-red-900/20' : 'border-gray-300'">
                                     <div class="cursor-pointer py-2" @click="statusData.status = 'Already in siemens Warehouse'; if (!statusData.dunex_date) statusData.dunex_date = new Date().toISOString().split('T')[0]">
                                         <div class="flex items-center gap-3 mb-2">
                                             <div class="w-3 h-3 rounded-full" :class="statusData.status === 'Already in siemens Warehouse' ? 'bg-red-600' : 'bg-gray-300'"></div>
                                             <span class="text-base font-medium" :class="statusData.status === 'Already in siemens Warehouse' ? 'text-red-700 dark:text-red-300 font-bold' : 'text-gray-600 dark:text-gray-400'">Tiba di Dunex</span>
                                         </div>
                                         <div class="ml-6">
                                             <label class="text-xs text-gray-500 dark:text-gray-400 block mb-1">Tanggal Tiba Dunex:</label>
                                             <input v-model="statusData.dunex_date" type="date" class="w-full px-3 py-1.5 text-sm border-2 border-gray-300 rounded bg-white dark:bg-gray-800 text-gray-800 dark:text-gray-200 focus:ring-2 ring-red-500 outline-none" @click.stop />
                                         </div>
                                     </div>
                                 </div>
                                 
                                 <!-- Tiba Hokiindo -->
                                 <div class="border-l-4 pl-3 transition-all" :class="statusData.status === 'Already in Hokiindo Raya' ? 'border-red-600 bg-red-50 dark:bg-red-900/20' : 'border-gray-300'">
                                     <div class="cursor-pointer py-2" @click="statusData.status = 'Already in Hokiindo Raya'; if (!statusData.hokiindo_date) statusData.hokiindo_date = new Date().toISOString().split('T')[0]">
                                         <div class="flex items-center gap-3 mb-2">
                                             <div class="w-3 h-3 rounded-full" :class="statusData.status === 'Already in Hokiindo Raya' ? 'bg-red-600' : 'bg-gray-300'"></div>
                                             <span class="text-base font-medium" :class="statusData.status === 'Already in Hokiindo Raya' ? 'text-red-700 dark:text-red-300 font-bold' : 'text-gray-600 dark:text-gray-400'">Tiba di Hokiindo (Siap Kirim)</span>
                                         </div>
                                         <div class="ml-6">
                                             <label class="text-xs text-gray-500 dark:text-gray-400 block mb-1">Tanggal Tiba Hokiindo:</label>
                                             <input v-model="statusData.hokiindo_date" type="date" class="w-full px-3 py-1.5 text-sm border-2 border-gray-300 rounded bg-white dark:bg-gray-800 text-gray-800 dark:text-gray-200 focus:ring-2 ring-red-500 outline-none" @click.stop />
                                         </div>
                                     </div>
                                 </div>
                             </div>
                         </div>
                         
                         <!-- Admin Notes -->
                         <div class="mt-4">
                             <label class="text-sm font-bold text-gray-700 dark:text-gray-300 mb-2 block">Keterangan Admin (Internal)</label>
                             <textarea v-model="statusData.admin_notes" rows="3" class="w-full bg-white dark:bg-gray-800 border-2 border-gray-300 dark:border-gray-600 p-3 text-sm focus:ring-2 ring-red-500 dark:ring-red-400 outline-none rounded placeholder-gray-400" placeholder="Tulis catatan internal di sini..."></textarea>
                         </div>
                     </div>
                 </div>
              </div>
          </div>

          <!-- Footer with buttons - Always visible at bottom -->
          <div class="sticky bottom-0 p-4 bg-white dark:bg-gray-900 border-t border-gray-200 dark:border-gray-700 flex justify-end items-center gap-4">
              <button @click="isModalOpen = false" class="px-6 py-2.5 text-gray-600 hover:text-gray-900 dark:text-gray-400 dark:hover:text-white text-sm font-bold border border-gray-300 dark:border-gray-600 rounded hover:bg-gray-50 dark:hover:bg-gray-800 transition-colors">BATAL</button>
              <button @click="saveUpdate" :disabled="isSubmitting" class="bg-red-600 hover:bg-red-700 text-white px-8 py-2.5 font-bold text-sm rounded shadow-lg active:scale-95 transition-all flex items-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"><Loader2 v-if="isSubmitting" class="w-4 h-4 animate-spin" /> {{ isSubmitting ? 'SAVING...' : isBulkMode ? 'UPDATE ALL' : 'UPDATE ITEM' }}</button>
          </div>
        </SheetContent>
      </Sheet>

      <!-- Excel Import Confirmation Modal -->
      <div v-if="isExcelModalOpen" class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm p-4 overflow-y-auto animate-in fade-in duration-200">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl shadow-2xl w-full max-w-4xl max-h-[85vh] flex flex-col overflow-hidden font-sans relative">
          
          <!-- Loading overlay during save -->
          <div v-if="isExcelParsing" class="absolute inset-0 bg-slate-950/50 backdrop-blur-[2px] z-50 flex flex-col items-center justify-center space-y-4">
            <div class="bg-white dark:bg-slate-900 p-6 rounded-xl shadow-2xl border border-slate-200/80 dark:border-slate-800 flex flex-col items-center space-y-3 max-w-sm text-center">
              <RefreshCw class="w-10 h-10 text-emerald-600 dark:text-emerald-400 animate-spin" />
              <h4 class="font-bold text-sm text-slate-900 dark:text-white">Menyimpan Perubahan...</h4>
              <p class="text-[11px] text-slate-500 dark:text-slate-400 leading-normal">Sedang mengirim data pembaruan pelacakan ke database, mohon jangan tutup halaman ini.</p>
              
              <!-- Progress bar -->
              <div class="w-full bg-slate-100 dark:bg-slate-800 h-2 rounded-full overflow-hidden mt-2">
                <div class="bg-emerald-600 h-full transition-all duration-300" :style="{ width: `${excelRowsToUpdate.length > 0 ? (excelProgressCount / excelRowsToUpdate.length) * 100 : 0}%` }"></div>
              </div>
              <span class="text-[10px] font-bold text-slate-600 dark:text-slate-400">
                Memproses {{ excelProgressCount }} dari {{ excelRowsToUpdate.length }} item
              </span>
            </div>
          </div>
          
          <!-- Header -->
          <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 bg-slate-50 dark:bg-slate-950/50 flex justify-between items-center shrink-0">
            <div>
              <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2">
                <FileSpreadsheet class="w-5 h-5 text-emerald-600 dark:text-emerald-400"/>
                Konfirmasi Update Status (Excel)
              </h3>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
                Ditemukan <strong>{{ excelRowsToUpdate.length }}</strong> item yang cocok dengan HSO ini. Silakan tinjau perbedaan di bawah sebelum menerapkan.
              </p>
            </div>
            <button @click="isExcelModalOpen = false" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 text-xl font-bold p-1">&times;</button>
          </div>
          
          <!-- Table Grid Content -->
          <div class="p-6 overflow-y-auto flex-1 space-y-4">
            <div class="border rounded-lg overflow-hidden border-slate-200 dark:border-slate-800">
              <Table>
                <TableHeader class="bg-slate-100 dark:bg-slate-950 sticky top-0 z-10 shadow-sm">
                  <TableRow>
                    <TableHead class="font-bold text-xs text-slate-500">HPO Number</TableHead>
                    <TableHead class="font-bold text-xs text-slate-500">Item SKU</TableHead>
                    <TableHead class="font-bold text-xs text-slate-500">Status (Lama → Baru)</TableHead>
                    <TableHead class="font-bold text-xs text-slate-500">Ex-Works Date (Lama → Baru)</TableHead>
                    <TableHead class="font-bold text-xs text-slate-500">ETA Jakarta (Lama → Baru)</TableHead>
                    <TableHead class="font-bold text-xs text-slate-500">Delivery Date (Lama → Baru)</TableHead>
                  </TableRow>
                </TableHeader>
                <TableBody>
                  <TableRow 
                    v-for="(row, idx) in excelRowsToUpdate" 
                    :key="idx"
                    class="border-b border-slate-100 dark:border-slate-800/50 last:border-0 hover:bg-slate-50 dark:hover:bg-slate-800/30 transition-colors text-xs"
                  >
                    <TableCell class="font-bold">{{ row.hpoNumber }}</TableCell>
                    <TableCell class="font-medium text-slate-600 dark:text-slate-400">
                      <div>{{ row.itemCode }}</div>
                      <!-- Split Breakdown in Modal -->
                      <div v-if="row.splitBreakdown && row.splitBreakdown.length > 1" class="mt-1.5 space-y-1 bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-900/60 rounded-md p-2 text-[11px]">
                        <div class="font-bold text-amber-800 dark:text-amber-300 flex items-center gap-1">
                          <span>⚠️ Terpecah {{ row.splitBreakdown.length }} Jadwal Logistik:</span>
                        </div>
                        <div v-for="(sub, sIdx) in row.splitBreakdown" :key="sIdx" class="flex items-center justify-between gap-3 text-slate-700 dark:text-slate-300 pt-0.5 border-t border-amber-100 dark:border-amber-900/40 first:border-0 first:pt-0">
                          <span class="font-bold text-slate-800 dark:text-slate-200">{{ sub.qty ? `${sub.qty} Pcs` : '-' }}</span>
                          <span class="font-semibold text-amber-900 dark:text-amber-200">{{ sub.status }} ({{ sub.date }})</span>
                        </div>
                      </div>
                    </TableCell>
                    
                    <!-- Status -->
                    <TableCell>
                      <div class="flex flex-col">
                        <span class="text-slate-400 line-through">{{ row.dbStatus || '-' }}</span>
                        <span class="font-bold text-slate-900 dark:text-white" :class="row.dbStatus !== row.excelStatus && 'text-red-600 dark:text-red-400'">
                          {{ row.excelStatus || '-' }}
                        </span>
                      </div>
                    </TableCell>
                    
                    <!-- Exwork -->
                    <TableCell>
                      <div class="flex flex-col">
                        <span class="text-slate-400 line-through">{{ row.dbExwork || '-' }}</span>
                        <span v-if="row.excelExwork === '__waiting__'" class="font-bold text-amber-600 dark:text-amber-400 text-xs italic">
                          ⏳ Waiting for confirmation
                        </span>
                        <span v-else class="font-bold text-slate-900 dark:text-white" :class="row.dbExwork !== row.excelExwork && 'text-emerald-600 dark:text-emerald-400'">
                          {{ row.excelExwork || '-' }}
                        </span>
                      </div>
                    </TableCell>
                    
                    <!-- ETA -->
                    <TableCell>
                      <div class="flex flex-col">
                        <span class="text-slate-400 line-through">{{ row.dbEta || '-' }}</span>
                        <span class="font-bold text-slate-900 dark:text-white" :class="row.dbEta !== row.excelEta && 'text-emerald-600 dark:text-emerald-400'">
                          {{ row.excelEta || '-' }}
                        </span>
                      </div>
                    </TableCell>
                    
                    <!-- Delivery -->
                    <TableCell>
                      <div class="flex flex-col">
                        <span class="text-slate-400 line-through">{{ row.dbDelivery || '-' }}</span>
                        <span class="font-bold text-slate-900 dark:text-white" :class="row.dbDelivery !== row.excelDelivery && 'text-emerald-600 dark:text-emerald-400'">
                          {{ row.excelDelivery || '-' }}
                        </span>
                      </div>
                    </TableCell>
                  </TableRow>
                </TableBody>
              </Table>
            </div>
          </div>
          
          <!-- Footer Buttons -->
          <div class="px-6 py-4 border-t border-slate-100 dark:border-slate-800 bg-slate-50 dark:bg-slate-950/50 flex justify-end items-center gap-3 shrink-0">
            <button 
              @click="isExcelModalOpen = false" 
              class="px-5 py-2 text-slate-600 dark:text-slate-400 text-xs font-bold border border-slate-300 dark:border-slate-700 rounded hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors"
            >
              BATAL
            </button>
            <Button 
              @click="applyExcelUpdates" 
              :disabled="isExcelParsing"
              class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-6 py-2 transition-all flex items-center gap-1.5 shadow-md"
            >
              <RefreshCw v-if="isExcelParsing" class="w-3.5 h-3.5 animate-spin"/>
              {{ isExcelParsing ? 'Menyimpan...' : 'TERAPKAN UPDATE MASSAL' }}
            </Button>
          </div>
        </div>
      </div>

      <!-- SMART ALLOCATION & REAL STOCK SUMMARY SHEET -->
      <Sheet :open="isAllocationModalOpen" @update:open="isAllocationModalOpen = $event">
        <SheetContent side="right" class="w-full sm:w-[850px] sm:max-w-[850px] p-0 flex flex-col h-full bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-100">
          
          <!-- Sticky Header -->
          <SheetHeader class="p-6 pb-4 border-b border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shrink-0">
            <div class="flex items-start justify-between gap-4">
              <div class="space-y-1">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-100 dark:bg-blue-950/60 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800">
                    <PackageSearch class="w-3.5 h-3.5" />
                    Analisis Ketersediaan & Alokasi
                  </span>
                  <span v-if="selectedAllocationItem?.code" class="font-mono text-sm font-bold text-slate-900 dark:text-white bg-slate-100 dark:bg-slate-800 px-2 py-0.5 rounded">
                    {{ selectedAllocationItem?.code }}
                  </span>
                  <button 
                    v-if="selectedAllocationItem?.code" 
                    @click="copySku(selectedAllocationItem.code)" 
                    class="p-1 rounded hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 transition-colors" 
                    title="Salin SKU"
                  >
                    <component :is="copiedSku === selectedAllocationItem?.code ? CheckCircle2 : Copy" class="w-3.5 h-3.5" :class="copiedSku === selectedAllocationItem?.code ? 'text-emerald-600' : ''"/>
                  </button>
                </div>
                <SheetTitle class="text-xl font-extrabold text-slate-900 dark:text-white">
                  {{ selectedAllocationItem?.name || allocationData?.itemName || 'Detail Barang' }}
                </SheetTitle>
                <SheetDescription class="text-xs text-slate-500 dark:text-slate-400 flex items-center gap-2 flex-wrap">
                  <span>HSO Ini: <strong class="text-slate-700 dark:text-slate-200">{{ soDetail?.number || routeId }}</strong></span>
                  <span>•</span>
                  <span>Pelanggan: <strong class="text-slate-700 dark:text-slate-200">{{ soDetail?.client || '-' }}</strong></span>
                  <span>•</span>
                  <span>Kebutuhan: <strong class="text-red-600 dark:text-red-400">{{ selectedAllocationItem?.qty_remaining || (selectedAllocationItem?.qty_order - selectedAllocationItem?.qty_shipped) || 0 }} {{ selectedAllocationItem?.unit || 'Pcs' }}</strong></span>
                </SheetDescription>
              </div>
            </div>

            <!-- Catatan Sales di Accurate (jika ada) -->
            <div v-if="selectedAllocationItem?.admin_note" class="mt-3 p-2.5 rounded-lg bg-slate-100/80 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 text-xs flex items-start gap-2">
              <Info class="w-4 h-4 text-blue-600 dark:text-blue-400 shrink-0 mt-0.5" />
              <div class="leading-relaxed">
                <span class="font-bold text-slate-700 dark:text-slate-300">Catatan Sales di Accurate: </span>
                <span class="font-mono text-red-600 dark:text-red-400 font-semibold bg-red-50 dark:bg-red-950/40 px-1.5 py-0.5 rounded border border-red-200 dark:border-red-900/50">
                  "{{ selectedAllocationItem.admin_note }}"
                </span>
                <span class="text-slate-500 dark:text-slate-400 text-[11px] block mt-0.5">
                  Terkadang sales menulis "NO STOCK" saat penawaran dibuat, namun stok sebenarnya bisa saja masuk ke gudang atau ada stok bebas (ATS).
                </span>
              </div>
            </div>
          </SheetHeader>

          <!-- Scrollable Body -->
          <div class="p-6 space-y-6 overflow-y-auto flex-1">
            
            <!-- Loading State -->
            <div v-if="isLoadingAllocation" class="py-16 text-center space-y-4">
              <Loader2 class="w-10 h-10 animate-spin text-blue-600 mx-auto" />
              <p class="text-sm font-semibold text-slate-700 dark:text-slate-200">
                Menghubungkan ke API Accurate & menganalisis alokasi stok...
              </p>
              <p class="text-xs text-slate-400 max-w-sm mx-auto">
                Memeriksa stok fisik gudang, Available To Sell (ATS), reservasi SO lain, dan PO vendor aktif.
              </p>
            </div>

            <!-- Error State -->
            <div v-else-if="allocationError" class="p-5 rounded-xl bg-red-50 dark:bg-red-950/40 border border-red-200 dark:border-red-800 text-red-800 dark:text-red-300 space-y-3">
              <div class="flex items-center gap-2 font-bold text-sm">
                <AlertCircle class="w-5 h-5 text-red-600 shrink-0" />
                Gagal Memuat Data Alokasi
              </div>
              <p class="text-xs leading-relaxed">{{ allocationError }}</p>
              <Button size="sm" variant="outline" class="text-xs border-red-300" @click="openAllocationModal(selectedAllocationItem)">
                Coba Lagi
              </Button>
            </div>

            <!-- Content when loaded -->
            <template v-else-if="allocationData">

              <!-- 🎯 KESIMPULAN CERDAS / VERDICT CARD -->
              <div 
                class="p-5 rounded-2xl border transition-all shadow-sm space-y-3"
                :class="{
                  'bg-emerald-50 dark:bg-emerald-950/30 border-emerald-300 dark:border-emerald-800 text-emerald-950 dark:text-emerald-100': allocationData.verdict.color === 'emerald',
                  'bg-teal-50 dark:bg-teal-950/30 border-teal-300 dark:border-teal-800 text-teal-950 dark:text-teal-100': allocationData.verdict.color === 'teal',
                  'bg-amber-50 dark:bg-amber-950/30 border-amber-300 dark:border-amber-800 text-amber-950 dark:text-amber-100': allocationData.verdict.color === 'amber',
                  'bg-blue-50 dark:bg-blue-950/30 border-blue-300 dark:border-blue-800 text-blue-950 dark:text-blue-100': allocationData.verdict.color === 'blue',
                  'bg-purple-50 dark:bg-purple-950/30 border-purple-300 dark:border-purple-800 text-purple-950 dark:text-purple-100': allocationData.verdict.color === 'purple',
                  'bg-red-50 dark:bg-red-950/30 border-red-300 dark:border-red-800 text-red-950 dark:text-red-100': allocationData.verdict.color === 'red',
                  'bg-slate-100 dark:bg-slate-900 border-slate-300 dark:border-slate-800 text-slate-900 dark:text-slate-100': allocationData.verdict.color === 'slate'
                }"
              >
                <div class="flex items-center justify-between gap-3 flex-wrap">
                  <span 
                    class="px-2.5 py-1 rounded-full text-xs font-extrabold uppercase tracking-wide border shadow-2xs"
                    :class="{
                      'bg-emerald-100 dark:bg-emerald-900/60 border-emerald-300 dark:border-emerald-700 text-emerald-800 dark:text-emerald-200': allocationData.verdict.color === 'emerald',
                      'bg-teal-100 dark:bg-teal-900/60 border-teal-300 dark:border-teal-700 text-teal-800 dark:text-teal-200': allocationData.verdict.color === 'teal',
                      'bg-amber-100 dark:bg-amber-900/60 border-amber-300 dark:border-amber-700 text-amber-800 dark:text-amber-200': allocationData.verdict.color === 'amber',
                      'bg-blue-100 dark:bg-blue-900/60 border-blue-300 dark:border-blue-700 text-blue-800 dark:text-blue-200': allocationData.verdict.color === 'blue',
                      'bg-purple-100 dark:bg-purple-900/60 border-purple-300 dark:border-purple-700 text-purple-800 dark:text-purple-200': allocationData.verdict.color === 'purple',
                      'bg-red-100 dark:bg-red-900/60 border-red-300 dark:border-red-700 text-red-800 dark:text-red-200': allocationData.verdict.color === 'red',
                      'bg-slate-200 dark:bg-slate-800 border-slate-300 dark:border-slate-700 text-slate-800 dark:text-slate-200': allocationData.verdict.color === 'slate'
                    }"
                  >
                    {{ allocationData.verdict.badge }}
                  </span>
                  <span class="text-xs font-semibold opacity-75">
                    Analisis Otomatis Akurat
                  </span>
                </div>

                <div class="space-y-1.5">
                  <h4 class="text-base font-extrabold tracking-tight">
                    {{ allocationData.verdict.title }}
                  </h4>
                  <p class="text-xs leading-relaxed opacity-90">
                    {{ allocationData.verdict.summary }}
                  </p>
                </div>

                <!-- Rekomendasi Box -->
                <div class="pt-2 border-t border-black/10 dark:border-white/10 flex items-start gap-2 text-xs">
                  <Sparkles class="w-4 h-4 shrink-0 mt-0.5" />
                  <div class="leading-relaxed">
                    <strong>Rekomendasi Tindakan: </strong>
                    <span>{{ allocationData.verdict.recommendation }}</span>
                  </div>
                </div>

                <!-- CTA Khusus: Jika bisa diambil jadi stok -->
                <div v-if="allocationData.verdict.canTakeStock" class="pt-2">
                  <Button 
                    @click="takeStockForCurrentHso" 
                    class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs py-2.5 h-auto shadow-md gap-2 cursor-pointer"
                  >
                    <PackageCheck class="w-4 h-4" />
                    <span>Ambil / Proses {{ allocationData.verdict.takeableQty }} {{ allocationData.unit }} Siap Kirim untuk HSO Ini</span>
                  </Button>
                </div>
              </div>

              <!-- 📊 4 METRICS CARDS (STOK FISIK VS BEBAS) -->
              <div>
                <h5 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-3 flex items-center gap-1.5">
                  <Boxes class="w-4 h-4 text-blue-600" />
                  Kondisi Stok Accurate
                </h5>
                <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
                  
                  <!-- 1. Stok Fisik Gudang -->
                  <div class="bg-white dark:bg-slate-900 p-4 rounded-xl border border-slate-200 dark:border-slate-800 shadow-2xs space-y-1">
                    <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 block">Fisik Gudang</span>
                    <div class="text-2xl font-black text-slate-900 dark:text-white">
                      {{ allocationData.stockSummary.warehouse }}
                      <span class="text-xs font-medium text-slate-500">{{ allocationData.unit }}</span>
                    </div>
                    <span class="text-[10px] text-slate-400 block leading-tight">Total fisik di Accurate</span>
                  </div>

                  <!-- 2. Alokasi HSO Ini -->
                  <div 
                    class="p-4 rounded-xl border shadow-2xs space-y-1"
                    :class="allocationData.stockSummary.currentAllocated > 0 
                      ? 'bg-blue-50/70 dark:bg-blue-950/40 border-blue-300 dark:border-blue-800 text-blue-900 dark:text-blue-100' 
                      : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800'"
                  >
                    <span class="text-[10px] font-bold uppercase tracking-wider block" :class="allocationData.stockSummary.currentAllocated > 0 ? 'text-blue-700 dark:text-blue-400' : 'text-slate-400'">
                      Alokasi HSO Ini
                    </span>
                    <div class="text-2xl font-black" :class="allocationData.stockSummary.currentAllocated > 0 ? 'text-blue-700 dark:text-blue-300' : 'text-slate-400'">
                      {{ allocationData.stockSummary.currentAllocated }}
                      <span class="text-xs font-medium text-slate-500">{{ allocationData.unit }}</span>
                    </div>
                    <span class="text-[10px] text-slate-500 dark:text-slate-400 block leading-tight">Direservasi untuk pesanan ini</span>
                  </div>

                  <!-- 3. Alokasi HSO Lain -->
                  <div 
                    class="p-4 rounded-xl border shadow-2xs space-y-1"
                    :class="allocationData.stockSummary.otherAllocated > 0 
                      ? 'bg-amber-50/70 dark:bg-amber-950/40 border-amber-300 dark:border-amber-800 text-amber-900 dark:text-amber-100' 
                      : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800'"
                  >
                    <span class="text-[10px] font-bold uppercase tracking-wider block" :class="allocationData.stockSummary.otherAllocated > 0 ? 'text-amber-700 dark:text-amber-400' : 'text-slate-400'">
                      Alokasi HSO Lain
                    </span>
                    <div class="text-2xl font-black" :class="allocationData.stockSummary.otherAllocated > 0 ? 'text-amber-700 dark:text-amber-400' : 'text-slate-400'">
                      {{ allocationData.stockSummary.otherAllocated }}
                      <span class="text-xs font-medium text-slate-500">{{ allocationData.unit }}</span>
                    </div>
                    <span class="text-[10px] text-slate-500 dark:text-slate-400 block leading-tight">Terikat antrean pesanan lain</span>
                  </div>

                  <!-- 4. Siap Kirim HSO Ini -->
                  <div 
                    class="p-4 rounded-xl border shadow-2xs space-y-1 relative overflow-hidden"
                    :class="allocationData.stockSummary.availableForThisHso > 0 
                      ? 'bg-emerald-50/70 dark:bg-emerald-950/40 border-emerald-300 dark:border-emerald-800 text-emerald-900 dark:text-emerald-100' 
                      : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800'"
                  >
                    <div class="flex items-center justify-between gap-1">
                      <span class="text-[10px] font-bold uppercase tracking-wider block" :class="allocationData.stockSummary.availableForThisHso > 0 ? 'text-emerald-700 dark:text-emerald-400' : 'text-slate-400'">
                        Siap Kirim HSO Ini
                      </span>
                      <span v-if="allocationData.stockSummary.availableForThisHso > 0" class="px-1.5 py-0.2 bg-emerald-600 text-white text-[9px] font-extrabold rounded-full">Ready!</span>
                    </div>
                    <div class="text-2xl font-black" :class="allocationData.stockSummary.availableForThisHso > 0 ? 'text-emerald-700 dark:text-emerald-400' : 'text-slate-400'">
                      {{ allocationData.stockSummary.availableForThisHso }}
                      <span class="text-xs font-medium text-slate-500">{{ allocationData.unit }}</span>
                    </div>
                    <span class="text-[10px] text-slate-500 dark:text-slate-400 block leading-tight">Bisa diproses kirim sekarang</span>
                  </div>

                </div>

                <!-- Info PO Vendor jika ada -->
                <div v-if="allocationData.stockSummary.ordered > 0" class="mt-2.5 p-2 rounded-lg bg-blue-50/60 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-800 text-blue-800 dark:text-blue-300 text-xs flex items-center justify-between">
                  <span class="flex items-center gap-1.5 font-medium">
                    <Truck class="w-3.5 h-3.5 text-blue-600" />
                    Sedang Dipesan di PO Vendor:
                  </span>
                  <span class="font-bold">{{ allocationData.stockSummary.ordered }} {{ allocationData.unit }}</span>
                </div>
              </div>

              <!-- 🏢 DAFTAR ALOKASI PESANAN (HSO) -->
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <h5 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 flex items-center gap-1.5">
                    <Building2 class="w-4 h-4 text-blue-600" />
                    Distribusi Alokasi ke Sales Order (HSO)
                  </h5>
                  <span class="text-xs font-bold text-slate-500">
                    {{ allocationData.hsoAllocations.length }} Pesanan
                  </span>
                </div>

                <div v-if="allocationData.hsoAllocations.length === 0" class="p-6 text-center text-xs text-slate-400 bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800">
                  Tidak ada pesanan HSO lain yang menggunakan barang ini.
                </div>

                <div v-else class="space-y-2">
                  <div 
                    v-for="(hso, hIdx) in allocationData.hsoAllocations" 
                    :key="hIdx"
                    class="p-4 rounded-xl border transition-all bg-white dark:bg-slate-900"
                    :class="hso.is_current 
                      ? 'border-blue-400 dark:border-blue-600 ring-2 ring-blue-500/10 dark:ring-blue-500/20 shadow-xs' 
                      : 'border-slate-200 dark:border-slate-800'"
                  >
                    <div class="flex items-start justify-between gap-3">
                      <div class="space-y-1 flex-1 min-w-0">
                        <div class="flex items-center gap-2 flex-wrap">
                          <span 
                            class="px-2 py-0.5 rounded text-[10px] font-extrabold uppercase tracking-wide"
                            :class="hso.is_current ? 'bg-blue-600 text-white' : 'bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300'"
                          >
                            {{ hso.is_current ? '📌 HSO INI' : '🏢 HSO LAIN' }}
                          </span>
                          <RouterLink 
                            :to="`/sales-orders/${hso.so_number}`" 
                            target="_blank"
                            class="font-mono text-sm font-bold text-blue-600 dark:text-blue-400 hover:underline inline-flex items-center gap-1"
                          >
                            <span>{{ hso.so_number }}</span>
                            <ExternalLink class="w-3 h-3" />
                          </RouterLink>
                          <span class="text-xs text-slate-400">• {{ hso.trans_date }}</span>
                        </div>
                        <div class="text-xs font-semibold text-slate-800 dark:text-slate-200 truncate">
                          {{ hso.customer_name }}
                        </div>
                      </div>

                      <div class="text-right shrink-0">
                        <div class="text-xs font-bold text-slate-900 dark:text-white">
                          Order: {{ hso.qty_order }} {{ allocationData.unit }}
                        </div>
                        <div class="text-[11px] font-semibold" :class="hso.sisa_alokasi > 0 ? 'text-red-600 dark:text-red-400' : 'text-emerald-600 dark:text-emerald-400'">
                          Sisa: {{ hso.sisa_alokasi }} {{ allocationData.unit }}
                        </div>
                      </div>
                    </div>

                    <!-- PO Vendor terkait HSO ini jika ada -->
                    <div v-if="hso.hpos && hso.hpos.length > 0" class="mt-2 pt-2 border-t border-slate-100 dark:border-slate-800 flex items-center gap-1.5 flex-wrap text-[11px]">
                      <span class="text-slate-400 font-medium">PO Vendor:</span>
                      <span v-for="po in hso.hpos" :key="po" class="font-mono text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">
                        {{ po }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- 🚚 DAFTAR PO PENGADAAN VENDOR (HPO) -->
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <h5 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 flex items-center gap-1.5">
                    <Truck class="w-4 h-4 text-blue-600" />
                    Daftar Purchase Order Vendor (HPO)
                  </h5>
                  <span class="text-xs font-bold text-slate-500">
                    {{ allocationData.hpoAllocations.length }} PO
                  </span>
                </div>

                <div v-if="allocationData.hpoAllocations.length === 0" class="p-6 text-center text-xs text-slate-400 bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800">
                  Belum ada PO vendor yang tercatat untuk barang ini.
                </div>

                <div v-else class="space-y-2">
                  <div 
                    v-for="(hpo, pIdx) in allocationData.hpoAllocations" 
                    :key="pIdx"
                    class="p-4 rounded-xl border transition-all bg-white dark:bg-slate-900"
                    :class="hpo.is_for_current 
                      ? 'border-emerald-400 dark:border-emerald-600 ring-2 ring-emerald-500/10 dark:ring-emerald-500/20 shadow-xs' 
                      : 'border-slate-200 dark:border-slate-800'"
                  >
                    <div class="flex items-start justify-between gap-3">
                      <div class="space-y-1 flex-1 min-w-0">
                        <div class="flex items-center gap-2 flex-wrap">
                          <span 
                            class="px-2 py-0.5 rounded text-[10px] font-extrabold uppercase tracking-wide"
                            :class="hpo.is_for_current ? 'bg-emerald-600 text-white' : 'bg-amber-100 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300 border border-amber-300 dark:border-amber-700'"
                          >
                            {{ hpo.is_for_current ? '✓ KHUSUS HSO INI' : `⚠️ BUKAN HSO INI (Target: ${hpo.hso_target})` }}
                          </span>
                          <span class="font-mono text-sm font-bold text-slate-900 dark:text-white">
                            {{ hpo.po_number }}
                          </span>
                          <span class="text-xs text-slate-400">• {{ hpo.trans_date }}</span>
                        </div>
                        <div class="text-xs font-medium text-slate-600 dark:text-slate-400 truncate">
                          🏢 {{ hpo.vendor_name }}
                        </div>
                      </div>

                      <div class="text-right shrink-0">
                        <div class="text-xs font-bold text-slate-900 dark:text-white">
                          Dipesan: {{ hpo.quantity }} {{ allocationData.unit }}
                        </div>
                        <div class="text-[11px] font-medium text-slate-500">
                          Status: {{ hpo.status_name }}
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

            </template>
          </div>

          <!-- Sticky Footer -->
          <div class="p-4 border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shrink-0 flex items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <Button 
                variant="outline" 
                size="sm" 
                @click="copyAllocationSummary"
                :disabled="!allocationData"
                class="text-xs font-bold gap-1.5"
              >
                <Copy class="w-3.5 h-3.5" />
                <span>Salin Ringkasan</span>
              </Button>

              <RouterLink 
                v-if="selectedAllocationItem?.code"
                :to="`/tools/product-tracker?sku=${encodeURIComponent(selectedAllocationItem.code)}`"
                target="_blank"
                class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md border border-slate-200 dark:border-slate-700 text-xs font-bold text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors"
              >
                <Boxes class="w-3.5 h-3.5" />
                <span>Pelacak Lengkap</span>
                <ExternalLink class="w-3 h-3 opacity-60" />
              </RouterLink>
            </div>

            <Button 
              variant="default" 
              size="sm" 
              @click="isAllocationModalOpen = false"
              class="bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold px-6"
            >
              Tutup
            </Button>
          </div>

        </SheetContent>
      </Sheet>

      <!-- EMAIL REMINDER MODAL -->
      <div v-if="isEmailModalOpen" class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm">
        <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-2xl max-w-3xl w-full mx-4 flex flex-col border border-slate-200 dark:border-slate-800 max-h-[85vh] overflow-hidden animate-in zoom-in-95 duration-200 text-slate-900 dark:text-white">
          <!-- Header -->
          <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 bg-slate-50 dark:bg-slate-950/50 flex justify-between items-center shrink-0">
            <div>
              <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2">
                <Mail class="w-5 h-5 text-red-600 dark:text-red-400"/>
                Kirim Email Reminder HSO
              </h3>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
                Kirim resume produk HSO yang belum dikirim ke email info & sales Hokiindo.
              </p>
            </div>
            <button @click="isEmailModalOpen = false" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 text-xl font-bold p-1">&times;</button>
          </div>
          
          <!-- Content -->
          <div class="p-6 overflow-y-auto flex-1 space-y-4 text-sm">
            <!-- Recipients -->
            <div class="space-y-1">
              <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 uppercase">Penerima Email (Koma sebagai pemisah)</label>
              <input 
                v-model="emailForm.to" 
                type="text" 
                class="w-full px-3.5 py-2 border border-slate-200 dark:border-slate-800 rounded-lg bg-slate-50 dark:bg-slate-900 text-slate-800 dark:text-white focus:outline-none focus:ring-2 focus:ring-red-500 text-xs font-medium"
              />
            </div>

            <!-- Subject -->
            <div class="space-y-1">
              <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 uppercase">Subjek Email</label>
              <input 
                v-model="emailForm.subject" 
                type="text" 
                class="w-full px-3.5 py-2 border border-slate-200 dark:border-slate-800 rounded-lg bg-slate-50 dark:bg-slate-900 text-slate-800 dark:text-white focus:outline-none focus:ring-2 focus:ring-red-500 text-xs font-medium"
              />
            </div>

            <!-- Custom Message -->
            <div class="space-y-1">
              <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 uppercase">Pesan Tambahan (Opsional, di bagian atas resume)</label>
              <textarea 
                v-model="emailForm.customMessage" 
                rows="3" 
                placeholder="Contoh: Berikut resume status pengiriman produk HSO..."
                class="w-full px-3.5 py-2 border border-slate-200 dark:border-slate-800 rounded-lg bg-slate-50 dark:bg-slate-900 text-slate-800 dark:text-white focus:outline-none focus:ring-2 focus:ring-red-500 text-xs font-medium"
              ></textarea>
            </div>

            <!-- Email Preview -->
            <div class="space-y-1">
              <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 uppercase">Pratinjau Resume Email</label>
              <div class="border border-slate-200 dark:border-slate-800 rounded-lg p-4 bg-slate-50 dark:bg-slate-900/60 max-h-[30vh] overflow-y-auto text-xs space-y-4">
                <!-- Custom Message Preview -->
                <p class="font-medium whitespace-pre-line text-slate-700 dark:text-slate-300">
                  {{ emailForm.customMessage || 'Berikut resume status pengiriman produk HSO...' }}
                </p>
                
                <div v-if="siemensPushItems.length > 0" class="space-y-2 border-t pt-3 border-dashed border-slate-200 dark:border-slate-700">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="font-bold text-red-600 dark:text-red-400 uppercase tracking-wider text-[10px]">
                      🚨 KELOMPOK PUSH SIEMENS (NO STOCK + HPO AKTIF)
                    </h4>
                    <button 
                      @click="copyTableToClipboard('siemens')"
                      class="px-2 py-1 bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-[10px] font-bold text-slate-700 dark:text-slate-300 rounded border border-slate-200 dark:border-slate-700 transition-all flex items-center gap-1 active:scale-95 focus:ring-1 focus:ring-red-500"
                    >
                      <component :is="isSiemensCopied ? CheckCircle2 : Copy" class="w-3 h-3 text-slate-500" />
                      {{ isSiemensCopied ? 'Tabel Disalin!' : 'Copy Table' }}
                    </button>
                  </div>
                  <div class="border rounded-md overflow-hidden bg-white dark:bg-slate-800 border-slate-200 dark:border-slate-700">
                    <table class="w-full text-left border-collapse text-[11px]">
                      <thead class="bg-slate-50 dark:bg-slate-900 text-slate-500">
                        <tr>
                          <th class="p-2 font-semibold">SKU / Nama</th>
                          <th class="p-2 font-semibold">HPO</th>
                          <th class="p-2 font-semibold text-center">Qty</th>
                          <th class="p-2 font-semibold">Status</th>
                          <th class="p-2 font-semibold">Tanggal</th>
                        </tr>
                      </thead>
                      <tbody class="divide-y divide-slate-100 dark:divide-slate-700">
                        <tr v-for="item in siemensPushItems" :key="item.code" class="text-slate-700 dark:text-slate-300">
                          <td class="p-2">
                            <span class="font-bold font-mono">{{ item.code }}</span>
                            <span class="block text-[10px] text-slate-400 truncate max-w-[200px]">{{ item.name }}</span>
                          </td>
                          <td class="p-2 font-mono font-semibold">{{ item.hpo }}</td>
                          <td class="p-2 font-bold text-center">{{ item.qty }}</td>
                          <td class="p-2">
                            <span class="inline-block px-1.5 py-0.5 rounded bg-red-50 dark:bg-red-900/30 text-red-700 dark:text-red-300 text-[10px] font-bold border border-red-200 dark:border-red-800">
                              {{ item.status }}
                            </span>
                          </td>
                          <td class="p-2 font-mono">{{ item.date || '-' }}</td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                </div>

                <div v-if="undeliveredItems.length > 0" class="space-y-2 border-t pt-3 border-dashed border-slate-200 dark:border-slate-700">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="font-bold text-slate-800 dark:text-slate-200 uppercase tracking-wider text-[10px]">
                      📋 RESUME PRODUK SO (BELUM DIKIRIM PENUH)
                    </h4>
                    <button 
                      @click="copyTableToClipboard('resume')"
                      class="px-2 py-1 bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-[10px] font-bold text-slate-700 dark:text-slate-300 rounded border border-slate-200 dark:border-slate-700 transition-all flex items-center gap-1 active:scale-95 focus:ring-1 focus:ring-red-500"
                    >
                      <component :is="isResumeCopied ? CheckCircle2 : Copy" class="w-3 h-3 text-slate-500" />
                      {{ isResumeCopied ? 'Tabel Disalin!' : 'Copy Table' }}
                    </button>
                  </div>
                  <div class="border rounded-md overflow-hidden bg-white dark:bg-slate-800 border-slate-200 dark:border-slate-700">
                    <table class="w-full text-left border-collapse text-[11px]">
                      <thead class="bg-slate-50 dark:bg-slate-900 text-slate-500">
                        <tr>
                          <th class="p-2 font-semibold">SKU / Nama</th>
                          <th class="p-2 font-semibold text-center">Order</th>
                          <th class="p-2 font-semibold text-center">Terkirim</th>
                          <th class="p-2 font-semibold text-center">Sisa</th>
                          <th class="p-2 font-semibold">Status Utama</th>
                        </tr>
                      </thead>
                      <tbody class="divide-y divide-slate-100 dark:divide-slate-700">
                        <tr v-for="item in undeliveredItems" :key="item.code" class="text-slate-700 dark:text-slate-300">
                          <td class="p-2">
                            <span class="font-bold font-mono">{{ item.code }}</span>
                            <span class="block text-[10px] text-slate-400 truncate max-w-[200px]">{{ item.name }}</span>
                          </td>
                          <td class="p-2 text-center">{{ item.qty_order }}</td>
                          <td class="p-2 text-center text-red-600 dark:text-red-400 font-bold">{{ item.qty_shipped }}</td>
                          <td class="p-2 text-center text-red-600 dark:text-red-400 font-bold">{{ item.qty_remaining }}</td>
                          <td class="p-2">
                            <span class="inline-block px-1.5 py-0.5 rounded text-[10px] font-bold border" :class="item.statusClass">
                              {{ item.statusText }}
                            </span>
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Footer -->
          <div class="px-6 py-4 border-t border-slate-100 dark:border-slate-800 bg-slate-50 dark:bg-slate-950/30 flex justify-end gap-3 shrink-0">
            <Button variant="outline" @click="isEmailModalOpen = false" :disabled="isSendingEmail">BATAL</Button>
            <Button class="bg-red-600 hover:bg-red-700 text-white flex items-center gap-1.5" @click="sendReminderEmail" :disabled="isSendingEmail">
              <Loader2 v-if="isSendingEmail" class="w-4 h-4 animate-spin"/>
              <Mail v-else class="w-4 h-4"/>
              <span>{{ isSendingEmail ? 'MENGIRIM...' : 'KIRIM EMAIL' }}</span>
            </Button>
          </div>
        </div>
      </div>
    </div>

    <!-- ATTACHMENT PREVIEW MODAL -->
    <div 
      v-if="previewModalOpen" 
      class="fixed inset-0 z-50 flex items-center justify-center p-2 sm:p-6 bg-black/70 backdrop-blur-xs animate-in fade-in duration-200"
      @click.self="closeAttachmentPreview"
    >
      <div class="bg-white dark:bg-slate-900 w-full max-w-5xl rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 flex flex-col max-h-[94vh] overflow-hidden animate-in zoom-in-95 duration-150">
        <!-- Header -->
        <div class="px-5 py-3.5 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between gap-3 bg-slate-50/80 dark:bg-slate-950/50 shrink-0">
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-8 h-8 rounded-lg bg-red-100 dark:bg-red-950/50 flex items-center justify-center shrink-0">
              <FileText v-if="isPdfDoc(previewDoc)" class="w-4 h-4 text-red-600 dark:text-red-400" />
              <Paperclip v-else class="w-4 h-4 text-red-600 dark:text-red-400" />
            </div>
            <div class="min-w-0">
              <h3 class="text-sm font-bold text-slate-900 dark:text-white truncate">
                {{ previewDoc?.fileName || previewDoc?.name || previewDoc?.title || 'Preview Dokumen' }}
              </h3>
              <p class="text-[11px] text-slate-400 dark:text-slate-500">
                {{ previewDoc?.filesizeInMega || formatFileSize(previewDoc?.fileSize || previewDoc?.size || previewDoc?.filesize) }} &bull; Lampiran Accurate Online
              </p>
            </div>
          </div>

          <div class="flex items-center gap-1.5 shrink-0">
            <button 
              v-if="previewDocUrl" 
              @click="openInNewTab" 
              class="inline-flex items-center gap-1 text-xs font-semibold px-2.5 py-1.5 rounded-lg text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-800 transition-colors cursor-pointer"
              title="Buka di Tab Baru"
            >
              <ExternalLink class="w-3.5 h-3.5" />
              <span class="hidden sm:inline">Tab Baru</span>
            </button>

            <button 
              @click="downloadAttachment(previewDoc)" 
              class="inline-flex items-center gap-1 text-xs font-semibold px-2.5 py-1.5 rounded-lg bg-red-50 dark:bg-red-950/40 text-red-700 dark:text-red-300 hover:bg-red-100 dark:hover:bg-red-900/50 border border-red-200 dark:border-red-800 transition-colors cursor-pointer"
              title="Download File"
            >
              <Download class="w-3.5 h-3.5" />
              <span class="hidden sm:inline">Download</span>
            </button>

            <button 
              @click="closeAttachmentPreview" 
              class="p-1.5 text-slate-400 hover:text-slate-700 dark:hover:text-white rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors cursor-pointer"
              title="Tutup Preview"
            >
              <X class="w-5 h-5" />
            </button>
          </div>
        </div>

        <!-- Body Content -->
        <div class="flex-1 overflow-auto p-2 sm:p-3 bg-slate-100/80 dark:bg-slate-950/80 flex flex-col items-center justify-center min-h-[460px]">
          
          <!-- 1. PDF Viewer -->
          <iframe 
            v-if="isPdfDoc(previewDoc)" 
            :src="previewDocUrl" 
            class="w-full h-[80vh] rounded-xl border border-slate-200 dark:border-slate-800 bg-white" 
            title="PDF Document Preview"
          />

          <!-- 2. Image Viewer -->
          <div v-else-if="isImageDoc(previewDoc)" class="flex items-center justify-center p-3 w-full h-full">
            <img 
              :src="previewDocUrl" 
              :alt="previewDoc?.name" 
              class="max-h-[78vh] max-w-full rounded-xl object-contain shadow-md border border-slate-200/50 dark:border-slate-800"
            />
          </div>

          <!-- 3. CSV Spreadsheet Viewer -->
          <div v-else-if="getFileExt(previewDoc) === 'csv'" class="w-full h-[80vh] flex flex-col bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 overflow-hidden shadow-xs">
            <!-- CSV Toolbar -->
            <div class="px-4 py-2.5 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between gap-3 bg-slate-50/70 dark:bg-slate-950/50 shrink-0">
              <div class="flex items-center gap-2">
                <FileSpreadsheet class="w-4 h-4 text-emerald-600 dark:text-emerald-400" />
                <span class="text-xs font-bold text-slate-800 dark:text-slate-200">
                  {{ filteredCsvRows.length }} Baris &bull; {{ previewCsvHeaders.length }} Kolom
                </span>
              </div>
              <div class="flex items-center gap-2">
                <div class="relative">
                  <Search class="w-3.5 h-3.5 absolute left-2.5 top-1/2 -translate-y-1/2 text-slate-400" />
                  <input 
                    v-model="csvSearchQuery" 
                    type="text" 
                    placeholder="Cari di spreadsheet..." 
                    class="h-7 pl-8 pr-3 text-xs rounded-lg border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 text-slate-800 dark:text-slate-200 focus:outline-none focus:ring-1 focus:ring-red-500 w-44 sm:w-60"
                  />
                </div>
                <div class="flex items-center rounded-lg border border-slate-200 dark:border-slate-700 p-0.5 bg-slate-100 dark:bg-slate-800 text-[11px] font-semibold">
                  <button 
                    @click="csvViewMode = 'table'" 
                    class="px-2 py-0.5 rounded-md transition-colors"
                    :class="csvViewMode === 'table' ? 'bg-white dark:bg-slate-900 shadow-2xs text-slate-900 dark:text-white font-bold' : 'text-slate-500 hover:text-slate-800'"
                  >Tabel</button>
                  <button 
                    @click="csvViewMode = 'raw'" 
                    class="px-2 py-0.5 rounded-md transition-colors"
                    :class="csvViewMode === 'raw' ? 'bg-white dark:bg-slate-900 shadow-2xs text-slate-900 dark:text-white font-bold' : 'text-slate-500 hover:text-slate-800'"
                  >Raw</button>
                </div>
              </div>
            </div>

            <!-- CSV Table Mode -->
            <div v-if="csvViewMode === 'table'" class="flex-1 overflow-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead class="bg-slate-50 dark:bg-slate-950/80 text-slate-700 dark:text-slate-300 sticky top-0 border-b border-slate-200 dark:border-slate-800 z-10">
                  <tr>
                    <th class="p-2.5 font-bold border-r border-slate-200 dark:border-slate-800 w-10 text-center text-slate-400">#</th>
                    <th v-for="(h, hi) in previewCsvHeaders" :key="hi" class="p-2.5 font-bold border-r border-slate-200 dark:border-slate-800 last:border-r-0 whitespace-nowrap">
                      {{ h }}
                    </th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100 dark:divide-slate-800">
                  <tr v-for="(r, ri) in filteredCsvRows" :key="ri" class="hover:bg-slate-50/70 dark:hover:bg-slate-800/40 transition-colors">
                    <td class="p-2 text-center text-slate-400 border-r border-slate-100 dark:border-slate-800 font-mono text-[10px]">{{ ri + 1 }}</td>
                    <td v-for="(cell, ci) in r" :key="ci" class="p-2 text-slate-800 dark:text-slate-200 border-r border-slate-100 dark:border-slate-800 last:border-r-0 whitespace-nowrap">
                      {{ cell }}
                    </td>
                  </tr>
                  <tr v-if="filteredCsvRows.length === 0">
                    <td :colspan="previewCsvHeaders.length + 1" class="p-8 text-center text-slate-400 italic">
                      Tidak ada data yang cocok dengan pencarian.
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <!-- CSV Raw Mode -->
            <div v-else class="flex-1 overflow-auto p-4 bg-slate-900 text-slate-100 font-mono text-xs leading-relaxed whitespace-pre select-text">
              {{ previewTextContent }}
            </div>
          </div>

          <!-- 4. Text & Code Viewer (TXT, JSON, LOG, XML, SQL, HTML) -->
          <div v-else-if="isTextDoc(previewDoc)" class="w-full h-[80vh] flex flex-col bg-slate-900 text-slate-100 rounded-xl border border-slate-800 overflow-hidden shadow-xs">
            <div class="px-4 py-2 border-b border-slate-800 flex items-center justify-between shrink-0 bg-slate-950/60">
              <div class="flex items-center gap-2">
                <FileCode class="w-4 h-4 text-indigo-400" />
                <span class="text-xs font-mono text-slate-300">{{ getFileExt(previewDoc).toUpperCase() }} Document</span>
              </div>
              <button 
                @click="copyPreviewText" 
                class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-xs font-semibold text-slate-300 hover:text-white hover:bg-slate-800 transition-colors"
              >
                <Check v-if="isTextCopied" class="w-3.5 h-3.5 text-emerald-400" />
                <Copy v-else class="w-3.5 h-3.5" />
                <span>{{ isTextCopied ? 'Tersalin!' : 'Salin Teks' }}</span>
              </button>
            </div>
            <pre class="flex-1 overflow-auto p-4 text-xs font-mono leading-relaxed whitespace-pre-wrap select-text text-slate-200">{{ previewTextContent }}</pre>
          </div>

          <!-- 5. Video Player (MP4, WEBM, MOV) -->
          <div v-else-if="isVideoDoc(previewDoc)" class="flex flex-col items-center justify-center p-3 w-full max-w-4xl">
            <video 
              controls 
              autoplay 
              class="max-h-[76vh] max-w-full rounded-xl shadow-lg border border-slate-800 bg-black" 
              :src="previewDocUrl"
            >
              Browser Anda tidak mendukung pemutar video HTML5.
            </video>
          </div>

          <!-- 6. Audio Player (MP3, WAV, M4A) -->
          <div v-else-if="isAudioDoc(previewDoc)" class="p-8 text-center space-y-4 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-md max-w-md w-full">
            <div class="w-16 h-16 rounded-full bg-amber-50 dark:bg-amber-950/50 flex items-center justify-center mx-auto text-amber-600">
              <Music class="w-8 h-8" />
            </div>
            <div>
              <h4 class="text-sm font-bold text-slate-900 dark:text-white">{{ previewDoc?.name }}</h4>
              <p class="text-xs text-slate-400 mt-0.5">Pemutar Audio</p>
            </div>
            <audio controls class="w-full" :src="previewDocUrl"></audio>
          </div>

          <!-- 7. Office Documents (Word / Excel / PowerPoint) -->
          <div v-else-if="isOfficeDoc(previewDoc)" class="text-center p-8 space-y-4 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 max-w-md shadow-md">
            <div class="w-16 h-16 rounded-2xl bg-blue-50 dark:bg-blue-950/40 border border-blue-100 dark:border-blue-900/50 flex items-center justify-center mx-auto text-blue-600">
              <FileSpreadsheet v-if="getFileExt(previewDoc).includes('xls')" class="w-8 h-8 text-emerald-600" />
              <FileText v-else class="w-8 h-8 text-blue-600" />
            </div>
            <div>
              <h4 class="text-sm font-bold text-slate-900 dark:text-white">{{ previewDoc?.name }}</h4>
              <p class="text-xs text-slate-400 mt-1">Dokumen Microsoft Office ({{ getFileExt(previewDoc).toUpperCase() }})</p>
            </div>
            <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed">
              Dokumen ini dapat dibuka langsung di aplikasi Office/Excel Anda atau diunduh ke komputer.
            </p>
            <div class="flex items-center justify-center gap-2 pt-2">
              <Button @click="downloadAttachment(previewDoc)" class="bg-red-600 hover:bg-red-700 text-white gap-1.5 shadow-sm">
                <Download class="w-4 h-4" /> Download Dokumen
              </Button>
              <button 
                v-if="previewDocUrl" 
                @click="openInNewTab" 
                class="inline-flex items-center gap-1 text-xs font-semibold px-3 py-2 rounded-lg border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 cursor-pointer"
              >
                <ExternalLink class="w-3.5 h-3.5" /> Buka di Tab Baru
              </button>
            </div>
          </div>

          <!-- 8. Fallback for Other Files -->
          <div v-else class="text-center p-8 space-y-4 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 max-w-md shadow-md">
            <div class="w-16 h-16 rounded-2xl bg-slate-100 dark:bg-slate-800 flex items-center justify-center mx-auto text-slate-500">
              <Paperclip class="w-8 h-8" />
            </div>
            <div>
              <h4 class="text-sm font-bold text-slate-900 dark:text-white">{{ previewDoc?.name }}</h4>
              <p class="text-xs text-slate-400 mt-1">{{ getFileExt(previewDoc).toUpperCase() || 'Berkas' }} &bull; {{ previewDoc?.filesizeInMega || formatFileSize(previewDoc?.fileSize || previewDoc?.size) }}</p>
            </div>
            <p class="text-xs text-slate-500 dark:text-slate-400">
              Klik tombol di bawah untuk mengunduh dan melihat berkas ini di perangkat Anda.
            </p>
            <Button @click="downloadAttachment(previewDoc)" class="bg-red-600 hover:bg-red-700 text-white gap-2 shadow-sm">
              <Download class="w-4 h-4" /> Download File
            </Button>
          </div>

        </div>
      </div>
    </div>
  </div>
</div>

    <!-- Floating Bottom Action Bar (When items are checked) -->
    <transition enter-active-class="transform transition ease-out duration-300" enter-from-class="translate-y-full opacity-0" enter-to-class="translate-y-0 opacity-100" leave-active-class="transform transition ease-in duration-200" leave-from-class="translate-y-0 opacity-100" leave-to-class="translate-y-full opacity-0">
      <div v-if="selectedItemCodes.length > 0" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-40 bg-slate-900/95 dark:bg-slate-800/95 backdrop-blur-md text-white px-4 sm:px-5 py-2.5 sm:py-3 rounded-2xl shadow-2xl border border-slate-700/80 flex items-center gap-3 sm:gap-4 max-w-[95vw] sm:max-w-2xl font-sans">
        <div class="flex items-center gap-2">
          <div class="w-6 h-6 rounded-full bg-blue-600 flex items-center justify-center font-bold text-xs text-white">
            {{ selectedItemCodes.length }}
          </div>
          <span class="text-xs font-semibold text-slate-200 hidden sm:inline">item dipilih</span>
        </div>

        <div class="h-4 w-px bg-slate-700"></div>

        <div class="flex items-center gap-2">
          <button 
            @click="openPickingListModal" 
            class="h-8 px-3 text-xs font-bold rounded-xl bg-blue-600 hover:bg-blue-500 text-white flex items-center gap-1.5 transition-all shadow-md hover:shadow-blue-500/25 cursor-pointer"
          >
            <ClipboardCheck class="w-3.5 h-3.5" />
            <span>Rencana Pengiriman</span>
          </button>

          <button 
            v-if="canWrite"
            @click="openBulkEditModal" 
            class="h-8 px-3 text-xs font-semibold rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 flex items-center gap-1.5 transition-all cursor-pointer"
          >
            <Layers class="w-3.5 h-3.5" />
            <span class="hidden sm:inline">Update Status</span>
          </button>

          <button 
            @click="selectedItemCodes = []" 
            class="p-1.5 text-slate-400 hover:text-white rounded-lg transition-colors cursor-pointer"
            title="Batal Pilih"
          >
            <X class="w-4 h-4" />
          </button>
        </div>
      </div>
    </transition>

    <!-- MODAL: RENCANA PENGIRIMAN (PENYIAPAN GUDANG) -->
    <div v-if="isPickingModalOpen" class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6 overflow-y-auto font-sans">
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-4xl w-full max-h-[92vh] flex flex-col shadow-2xl overflow-hidden animate-in fade-in zoom-in-95 duration-200">
        
        <!-- Modal Header -->
        <div class="px-6 py-4 border-b border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 flex items-center justify-between shrink-0">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-blue-50 dark:bg-blue-950/50 border border-blue-200 dark:border-blue-800 flex items-center justify-center text-blue-600 dark:text-blue-400 shrink-0">
              <ClipboardCheck class="w-5 h-5" />
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white">
                Rencana Pengiriman Barang
              </h3>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
                {{ soDetail?.number }} &bull; {{ soDetail?.client }} <span v-if="soDetail?.po_number">&bull; PO: {{ soDetail.po_number }}</span>
              </p>
            </div>
          </div>
          <button 
            @click="isPickingModalOpen = false" 
            class="p-2 text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors cursor-pointer"
          >
            <X class="w-5 h-5" />
          </button>
        </div>

        <!-- Modal Body -->
        <div class="overflow-y-auto p-5 sm:p-6 space-y-5 custom-scrollbar flex-1 bg-slate-50/50 dark:bg-slate-950/20">
          
          <!-- SECTION 1: TANGGAL & KETERANGAN PENGIRIMAN -->
          <div class="bg-white dark:bg-slate-900 p-4 sm:p-5 rounded-xl border border-slate-200 dark:border-slate-800 shadow-2xs space-y-3">
            <div class="flex items-center gap-2 pb-2 border-b border-slate-100 dark:border-slate-800 text-xs font-bold text-slate-700 dark:text-slate-300 uppercase tracking-wider">
              <Calendar class="w-4 h-4 text-blue-600 dark:text-blue-400" />
              <span>Detail Penyiapan &amp; Logistik</span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 text-xs">
              <!-- Tanggal Rencana Kirim -->
              <div>
                <label class="block font-bold text-slate-700 dark:text-slate-300 mb-1">
                  Tanggal Rencana Kirim <span class="text-red-500">*</span>
                </label>
                <input 
                  type="date" 
                  v-model="pickingPlan.planDate"
                  class="w-full px-3 py-1.5 h-9 rounded-lg border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 text-slate-900 dark:text-slate-100 text-xs focus:ring-1 focus:ring-blue-500"
                />
              </div>

              <!-- Keterangan -->
              <div class="sm:col-span-2">
                <label class="block font-bold text-slate-700 dark:text-slate-300 mb-1">
                  Keterangan
                </label>
                <textarea 
                  v-model="pickingPlan.notes"
                  rows="3"
                  placeholder="Keterangan untuk tim gudang (misal: packing khusus, cek kelengkapan, barang fragile, dsb.)..."
                  class="w-full px-3 py-2 rounded-lg border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 text-slate-900 dark:text-slate-100 text-xs focus:ring-1 focus:ring-blue-500 resize-y min-h-[50px]"
                ></textarea>
              </div>
            </div>
          </div>

          <!-- SECTION 2: DAFTAR BARANG YANG DISIAPKAN -->
          <div class="bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 shadow-2xs overflow-hidden">
            <div class="px-4 py-3 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between flex-wrap gap-2">
              <div class="flex items-center gap-2">
                <span class="text-xs font-bold text-slate-800 dark:text-slate-200 uppercase tracking-wider">
                  Daftar Barang yang Disiapkan
                </span>
                <span class="text-xs font-semibold px-2 py-0.5 rounded-full bg-blue-50 dark:bg-blue-950 text-blue-600 dark:text-blue-400 border border-blue-200 dark:border-blue-900">
                  {{ pickingPlan.items.length }} Item &bull; Total {{ totalPickingQty }} Unit
                </span>
              </div>
              <span class="text-[11px] text-slate-400">
                Atur kuantitas jika pengiriman dilakukan parsial (sebagian).
              </span>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-xs text-left">
                <thead class="bg-slate-50 dark:bg-slate-800/60 text-slate-500 dark:text-slate-400 font-bold border-b border-slate-200 dark:border-slate-800">
                  <tr>
                    <th class="py-2.5 px-3 text-center w-10">No</th>
                    <th class="py-2.5 px-3">Produk &amp; Deskripsi</th>
                    <th class="py-2.5 px-3 min-w-[200px]">Status &amp; Keterangan Logistik</th>
                    <th class="py-2.5 px-2 text-center w-14">Order</th>
                    <th class="py-2.5 px-2 text-center w-14">Terkirim</th>
                    <th class="py-2.5 px-2 text-center w-14">Sisa</th>
                    <th class="py-2.5 px-3 text-center w-36">Qty Disiapkan</th>
                    <th class="py-2.5 px-2 text-center w-10"></th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100 dark:divide-slate-800">
                  <tr v-for="(it, idx) in pickingPlan.items" :key="it.code" class="hover:bg-slate-50/60 dark:hover:bg-slate-800/40">
                    <td class="py-2.5 px-3 text-center text-slate-400 font-mono align-top pt-3">{{ idx + 1 }}</td>
                    <td class="py-2.5 px-3 align-top">
                      <div class="font-mono font-bold text-slate-900 dark:text-slate-100 text-xs">{{ it.code }}</div>
                      <div class="text-[11px] text-slate-600 dark:text-slate-400 font-medium mt-0.5">{{ it.name }}</div>
                      <div v-if="it.admin_note" class="text-[10px] text-slate-400 italic mt-0.5">Note: {{ it.admin_note }}</div>
                    </td>

                    <!-- Status & Keterangan Logistik -->
                    <td class="py-2.5 px-3 align-top space-y-1.5">
                      <!-- Badge Status Utama Logistik -->
                      <div v-if="it.status" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-md border text-[11px] font-bold shadow-2xs" :class="it.status.class">
                        <component :is="it.status.icon" class="w-3.5 h-3.5 shrink-0" />
                        <span>{{ it.status.text }}</span>
                        <span v-if="it.status.arrivalDate" class="text-[10px] opacity-85 font-normal">({{ it.status.arrivalDate }})</span>
                      </div>

                      <!-- Alert Partial Arrival (Barang baru tiba sebagian dari PO) -->
                      <div v-if="it.arrivalInfo?.isPartial" class="flex items-center gap-1.5 text-[10px] font-bold text-amber-800 dark:text-amber-300 bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 px-2 py-1 rounded">
                        <AlertTriangle class="w-3.5 h-3.5 text-amber-600 shrink-0" />
                        <span>Tiba Sebagian: Baru tiba {{ it.arrivalInfo.arrivedQty }} {{ it.unit }} (Sisa {{ it.arrivalInfo.remainingToArrive }} {{ it.unit }} masih proses kirim)</span>
                      </div>

                      <!-- Breakdown HPO & Forwarder Sub-Schedules / HRI -->
                      <div v-if="it.hpoEntries && it.hpoEntries.length > 0" class="space-y-1 pt-1 border-t border-slate-100 dark:border-slate-800 text-[10px]">
                        <div v-for="hpo in it.hpoEntries" :key="hpo.poNumber" class="p-1.5 rounded-lg bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/60 space-y-1">
                          <div class="flex items-center justify-between gap-1 flex-wrap">
                            <span class="font-bold text-blue-700 dark:text-blue-300 font-mono">{{ hpo.poNumber }}</span>
                            <span v-if="hpo.quantity" class="text-[9.5px] font-bold text-slate-600 dark:text-slate-400">Order: {{ hpo.quantity }} {{ it.unit }}</span>
                          </div>
                          <div v-if="hpo.vendorName" class="text-[9px] text-slate-500 dark:text-slate-400 truncate">🏢 {{ hpo.vendorName }}</div>

                          <!-- HRI Received info -->
                          <div v-if="getHriInfo(it.rawItem, hpo.poNumber)" class="flex items-center gap-1 text-emerald-700 dark:text-emerald-300 font-semibold text-[9.5px]">
                            <CheckCircle2 class="w-3 h-3 text-emerald-500 shrink-0" />
                            <span>Tiba di Hokiindo ({{ formatDateSimple(getHriInfo(it.rawItem, hpo.poNumber)?.trans_date) }}): {{ getHriInfo(it.rawItem, hpo.poNumber)?.quantity }} {{ it.unit }}</span>
                            <span class="font-mono text-[9px] text-emerald-600 dark:text-emerald-400">[{{ getHriInfo(it.rawItem, hpo.poNumber)?.number }}]</span>
                          </div>

                          <!-- Forwarder Sub-Schedules -->
                          <div v-if="getPendingHpoSubSchedules(it.rawItem, hpo.poNumber).length > 0" class="space-y-0.5 pt-0.5">
                            <div v-for="(sub, sIdx) in getPendingHpoSubSchedules(it.rawItem, hpo.poNumber)" :key="sIdx" class="flex items-center justify-between gap-1 text-[9px]">
                              <span class="font-medium text-slate-600 dark:text-slate-400 flex items-center gap-1">
                                <span class="w-1 h-1 rounded-full bg-slate-400"></span>
                                {{ sub.qty ? `${sub.qty} ${it.unit}` : '' }}
                              </span>
                              <span class="px-1.5 py-0.2 rounded font-semibold border text-[9px]" :class="getLogisticsBadgeClass(sub.status)">
                                {{ sub.status }} <span v-if="sub.date && sub.date !== '-'">({{ sub.date }})</span>
                              </span>
                            </div>
                          </div>
                        </div>
                      </div>

                      <!-- Pure Stock Info -->
                      <div v-else-if="it.qty_to_order === 0 || getNoteType(it.admin_note) === 'stock'" class="flex items-center gap-1 text-[10px] font-semibold text-emerald-700 dark:text-emerald-300">
                        <Package class="w-3 h-3 text-emerald-600 shrink-0" />
                        <span>Barang dari persediaan/stok gudang Hokiindo</span>
                      </div>

                      <!-- Indikator Partial Pengiriman jika sudah terkirim sebagian ke customer -->
                      <div v-if="it.qty_shipped > 0" class="flex items-center gap-1.5 text-[10px] font-bold text-amber-700 dark:text-amber-400 bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 px-2 py-0.5 rounded">
                        <Truck class="w-3 h-3 text-amber-600 shrink-0" />
                        <span>Sebagian Terkirim ke Customer: Sudah terkirim {{ it.qty_shipped }} {{ it.unit }}</span>
                      </div>

                      <!-- Catatan Logistik Admin -->
                      <div v-if="it.logistics_note && !it.logistics_note.includes('[UNLINKED]') && !it.logistics_note.includes('Auto-synced')" class="p-1.5 rounded bg-slate-100 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700 text-[10px] text-slate-700 dark:text-slate-300 leading-tight">
                        <span class="font-bold text-slate-500 uppercase tracking-wider text-[9px] block mb-0.5">Ket. Logistik:</span>
                        <span class="whitespace-pre-line">{{ it.logistics_note }}</span>
                      </div>
                    </td>

                    <td class="py-2.5 px-2 text-center align-top font-medium text-slate-600 dark:text-slate-400 pt-3">{{ it.qty_order }}</td>
                    <td class="py-2.5 px-2 text-center align-top font-bold text-slate-700 dark:text-slate-300 pt-3">
                      <span :class="it.qty_shipped > 0 ? 'text-amber-600 dark:text-amber-400 bg-amber-50 dark:bg-amber-950/50 px-1.5 py-0.5 rounded border border-amber-200 dark:border-amber-800' : ''">{{ it.qty_shipped }}</span>
                    </td>
                    <td class="py-2.5 px-2 text-center align-top font-bold text-red-600 dark:text-red-400 pt-3">{{ it.qty_remaining }}</td>
                    <td class="py-2.5 px-3 text-center align-top pt-2.5">
                      <div class="flex items-center justify-center gap-1.5">
                        <input 
                          type="number" 
                          min="1"
                          :max="it.qty_remaining > 0 ? it.qty_remaining : undefined"
                          v-model.number="it.qty_pick"
                          class="w-16 h-8 text-center text-xs font-bold rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 text-slate-900 dark:text-slate-100 focus:ring-1 focus:ring-blue-500"
                        />
                        <span class="text-xs text-slate-500">{{ it.unit }}</span>
                        <button 
                          @click="setMaxPickQty(it)" 
                          class="text-[10px] px-1.5 py-1 rounded bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-400 hover:bg-slate-200 dark:hover:bg-slate-700 font-medium cursor-pointer"
                          title="Set ke sisa maksimal"
                        >
                          Max
                        </button>
                      </div>
                    </td>
                    <td class="py-2.5 px-2 text-center align-top pt-3">
                      <button 
                        @click="removePickingItem(idx)" 
                        class="p-1 text-slate-400 hover:text-red-600 rounded hover:bg-red-50 dark:hover:bg-red-950/50 transition-colors cursor-pointer"
                        title="Keluarkan dari rencana kirim ini"
                      >
                        <Trash2 class="w-3.5 h-3.5" />
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- SECTION 3: OPERATIONAL INSIGHT -->
          <div class="p-3.5 rounded-xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200/80 dark:border-blue-900/60 text-xs text-blue-900 dark:text-blue-300 flex items-start gap-2.5">
            <Info class="w-4 h-4 text-blue-600 dark:text-blue-400 shrink-0 mt-0.5" />
            <div class="leading-relaxed">
              <span class="font-bold">Penyiapan Barang Gudang:</span> Fitur ini digunakan untuk mempermudah tim gudang menyiapkan fisik barang sesuai daftar dan catatan. Surat Jalan resmi akan diterbitkan langsung dari Accurate Online nantinya.
            </div>
          </div>

        </div>

        <!-- Modal Footer -->
        <div class="px-6 py-3.5 border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 flex flex-wrap items-center justify-between gap-2 shrink-0">
          <div class="flex items-center gap-2">
            <!-- Cetak Print / PDF -->
            <button 
              @click="printPickingSlip" 
              class="h-9 px-3 text-xs font-semibold rounded-xl bg-slate-900 text-white hover:bg-slate-800 dark:bg-white dark:text-slate-900 dark:hover:bg-slate-100 flex items-center gap-1.5 transition-all shadow-xs cursor-pointer"
            >
              <Printer class="w-3.5 h-3.5" />
              <span>Cetak Rencana Kirim</span>
            </button>

            <!-- Salin WA Format -->
            <button 
              @click="copyWaFormat" 
              class="h-9 px-3 text-xs font-semibold rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-50 dark:hover:bg-slate-700 flex items-center gap-1.5 transition-colors cursor-pointer"
            >
              <component :is="isCopiedWaText ? CheckCircle2 : MessageSquare" class="w-3.5 h-3.5" :class="isCopiedWaText ? 'text-emerald-600' : 'text-slate-500'" />
              <span>{{ isCopiedWaText ? 'Format WA Tersalin!' : 'Salin Ringkasan WA' }}</span>
            </button>

            <!-- Export Excel -->
            <button 
              @click="exportPickingExcel" 
              class="h-9 px-3 text-xs font-semibold rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 text-emerald-700 dark:text-emerald-400 hover:bg-emerald-50 dark:hover:bg-emerald-950/40 flex items-center gap-1.5 transition-colors cursor-pointer"
            >
              <FileSpreadsheet class="w-3.5 h-3.5 text-emerald-600 dark:text-emerald-400" />
              <span>Export Excel</span>
            </button>
          </div>

          <div class="flex items-center gap-2">
            <button 
              @click="isPickingModalOpen = false" 
              class="h-9 px-3 text-xs font-semibold rounded-xl border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800 cursor-pointer"
            >
              Tutup
            </button>
            <button 
              @click="savePickingPlan" 
              class="h-9 px-4 text-xs font-bold rounded-xl bg-blue-600 hover:bg-blue-700 text-white shadow-xs transition-all flex items-center gap-1.5 cursor-pointer"
              :disabled="isSavingPickingPlan"
            >
              <Check class="w-3.5 h-3.5" />
              <span>Simpan Rencana Kirim</span>
            </button>
          </div>
        </div>

      </div>
    </div>

    <!-- PRINTABLE RENCANA PENGIRIMAN (Teleported directly to <body> so #app can be display:none during print) -->
    <Teleport to="body">
      <div id="printable-picking-slip" class="hidden font-sans text-black bg-white p-6 max-w-4xl mx-auto">
        <!-- Kop Dokumen Resmi PT Hokiindo Raya -->
        <div class="border-b-2 border-slate-900 pb-3 mb-4 flex justify-between items-start">
          <div>
            <h1 class="text-xl font-extrabold tracking-tight text-slate-900 uppercase">PT. HOKIINDO RAYA</h1>
          </div>
          <div class="text-right">
            <div class="inline-block bg-slate-900 text-white font-mono font-bold text-xs px-2.5 py-1 rounded">
              RENCANA PENGIRIMAN BARANG
            </div>
            <p class="text-[11px] font-mono font-bold mt-1 text-slate-800">RP-{{ soDetail?.number }}-{{ (pickingPlan.planDate || '').replace(/-/g, '') }}</p>
            <p class="text-[10px] text-slate-500">Tgl Cetak: {{ new Date().toLocaleDateString('id-ID') }}</p>
          </div>
        </div>

        <!-- Info Pesanan -->
        <div class="grid grid-cols-2 gap-4 text-xs mb-4 border border-slate-400 rounded p-3">
          <div class="space-y-1">
            <p><span class="font-bold w-28 inline-block">No. HSO:</span> {{ soDetail?.number }}</p>
            <p><span class="font-bold w-28 inline-block">Customer:</span> {{ soDetail?.client }}</p>
            <p><span class="font-bold w-28 inline-block">PO Customer:</span> {{ soDetail?.po_number || '-' }}</p>
            <p><span class="font-bold w-28 inline-block">Proyek:</span> {{ soDetail?.project || '-' }}</p>
          </div>
          <div class="space-y-1">
            <p><span class="font-bold w-28 inline-block">Tgl Rencana Kirim:</span> {{ formatDateSimple(pickingPlan.planDate) }}</p>
            <p v-if="pickingPlan.notes" class="whitespace-pre-wrap"><span class="font-bold w-28 inline-block">Keterangan:</span> {{ pickingPlan.notes }}</p>
          </div>
        </div>

        <!-- Tabel Item yang Disiapkan -->
        <table class="w-full text-xs border-collapse border border-slate-400 mb-6">
          <thead>
            <tr class="bg-slate-100 text-slate-900 border-b border-slate-400">
              <th class="border border-slate-400 p-2 text-center w-8">No</th>
              <th class="border border-slate-400 p-2 text-left w-36">Kode Produk (MLFB)</th>
              <th class="border border-slate-400 p-2 text-left">Nama / Deskripsi Barang</th>
              <th class="border border-slate-400 p-2 text-left w-44">Status &amp; Ket. Logistik</th>
              <th class="border border-slate-400 p-2 text-center w-14">Order</th>
              <th class="border border-slate-400 p-2 text-center w-14">Terkirim</th>
              <th class="border border-slate-400 p-2 text-center w-14">Sisa</th>
              <th class="border border-slate-400 p-2 text-center w-16">Qty Disiapkan</th>
              <th class="border border-slate-400 p-2 text-center w-12">Satuan</th>
              <th class="border border-slate-400 p-2 text-center w-16">Cek Fisik</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(it, idx) in pickingPlan.items" :key="idx" class="border-b border-slate-300">
              <td class="border border-slate-400 p-2 text-center">{{ idx + 1 }}</td>
              <td class="border border-slate-400 p-2 font-mono font-bold">{{ it.code }}</td>
              <td class="border border-slate-400 p-2">
                <div>{{ it.name }}</div>
                <div v-if="it.admin_note" class="text-[9px] italic text-slate-500">Note: {{ it.admin_note }}</div>
              </td>
              <td class="border border-slate-400 p-2 text-[10px]">
                <div class="font-bold text-slate-900">
                  {{ it.status?.text || (it.qty_shipped > 0 ? 'DIKIRIM SEBAGIAN' : 'SIAP DIKIRIM') }}
                </div>
                <div v-if="it.arrivalInfo?.isPartial" class="text-amber-800 font-semibold mt-0.5">
                  * Tiba Parsial: {{ it.arrivalInfo.arrivedQty }} dr {{ it.qty_remaining }} {{ it.unit }}
                </div>
                <div v-if="it.hpoEntries && it.hpoEntries.length > 0" class="text-slate-600 font-mono text-[9px] mt-0.5">
                  PO: {{ it.hpoEntries.map(h => h.poNumber).join(', ') }}
                </div>
                <div v-if="it.qty_shipped > 0" class="text-amber-700 font-semibold mt-0.5">
                  (Terkirim: {{ it.qty_shipped }} {{ it.unit }}, Sisa: {{ it.qty_remaining }} {{ it.unit }})
                </div>
                <div v-if="it.logistics_note" class="text-slate-600 italic mt-0.5">
                  Ket: {{ it.logistics_note }}
                </div>
              </td>
              <td class="border border-slate-400 p-2 text-center">{{ it.qty_order }}</td>
              <td class="border border-slate-400 p-2 text-center font-semibold">{{ it.qty_shipped }}</td>
              <td class="border border-slate-400 p-2 text-center font-bold text-red-700">{{ it.qty_remaining }}</td>
              <td class="border border-slate-400 p-2 text-center font-bold text-sm bg-slate-50">{{ it.qty_pick }}</td>
              <td class="border border-slate-400 p-2 text-center">{{ it.unit }}</td>
              <td class="border border-slate-400 p-2 text-center">
                <span class="inline-block w-4 h-4 border border-slate-700"></span>
              </td>
            </tr>
          </tbody>
        </table>

        <div class="text-[9px] text-slate-500 mt-4 text-center italic border-t border-dashed border-slate-300 pt-2">
          * Dokumen internal penyiapan barang gudang. Surat Jalan resmi akan diterbitkan langsung dari Accurate Online.
        </div>
      </div>
    </Teleport>
</template>

<style>
@media print {
  /* 1. Sembunyikan seluruh container aplikasi utama (#app) agar tidak menyisakan tinggi atau halaman kosong */
  #app {
    display: none !important;
  }

  /* 2. Format halaman cetak A4 */
  @page {
    size: A4 portrait;
    margin: 10mm;
  }

  html, body {
    background: #ffffff !important;
    color: #000000 !important;
    margin: 0 !important;
    padding: 0 !important;
    height: auto !important;
    min-height: 0 !important;
    overflow: visible !important;
  }

  /* 3. Tampilkan slip penyiapan barang secara presisi */
  #printable-picking-slip {
    display: block !important;
    position: static !important;
    width: 100% !important;
    max-width: 100% !important;
    margin: 0 !important;
    padding: 2mm !important;
    box-sizing: border-box !important;
    background: #ffffff !important;
    color: #000000 !important;
    box-shadow: none !important;
    border: none !important;
  }

  /* Cegah pemotongan halaman di tengah baris */
  #printable-picking-slip table {
    page-break-inside: auto;
  }
  #printable-picking-slip tr {
    page-break-inside: avoid;
    page-break-after: auto;
  }
  #printable-picking-slip thead {
    display: table-header-group;
  }
}

.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
.custom-scrollbar::-webkit-scrollbar-thumb { background-color: #cbd5e1; border-radius: 20px; }
.dark .custom-scrollbar::-webkit-scrollbar-thumb { background-color: #475569; }

/* Rich Text Editor Content Styles */
.rich-editor-content[contenteditable="true"]:empty:before {
  content: attr(data-placeholder);
  color: #94a3b8;
  pointer-events: none;
  font-style: italic;
  display: block;
}
.rich-editor-content ul {
  list-style-type: disc !important;
  padding-left: 1.5rem !important;
  margin: 0.5rem 0 !important;
}
.rich-editor-content ol {
  list-style-type: decimal !important;
  padding-left: 1.5rem !important;
  margin: 0.5rem 0 !important;
}
.rich-editor-content li {
  margin-bottom: 0.25rem !important;
  display: list-item !important;
}
.rich-editor-content blockquote {
  border-left: 3px solid #f97316 !important;
  padding-left: 0.75rem !important;
  margin: 0.5rem 0 !important;
  color: #64748b !important;
  font-style: italic !important;
}
.rich-editor-content pre {
  background-color: #0f172a !important;
  color: #f8fafc !important;
  padding: 0.5rem 0.75rem !important;
  border-radius: 0.5rem !important;
  font-family: monospace !important;
  font-size: 0.8rem !important;
  white-space: pre-wrap !important;
  margin: 0.5rem 0 !important;
}
</style>