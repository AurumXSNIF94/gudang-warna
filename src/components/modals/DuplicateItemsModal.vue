<template>
  <div class="duplicate-backdrop" @click.self="$emit('close')">
    <section class="duplicate-modal">
      <header class="duplicate-header">
        <div>
          <h5 class="mb-1 fw-bold"><i class="fas fa-clone text-warning me-2"></i>Duplicate Item Detection</h5>
          <div class="small text-muted">Pencocokan berdasarkan ERP Code + Color + Yarn Type</div>
        </div>
        <button class="btn-close-custom" @click="$emit('close')"><i class="fas fa-times"></i></button>
      </header>

      <div class="duplicate-summary">
        <div><strong>{{ duplicateGroups.length }}</strong><span>Kelompok duplikat</span></div>
        <div><strong>{{ duplicateCount }}</strong><span>Item terdeteksi</span></div>
      </div>

      <div class="duplicate-content">
        <div v-if="!duplicateGroups.length" class="empty-duplicates">
          <i class="fas fa-check-circle text-success"></i>
          <h6 class="fw-bold mt-2">Tidak ada duplikat</h6>
          <p class="small text-muted mb-0">Semua kombinasi ERP Code, Color, dan Yarn Type unik.</p>
        </div>

        <article v-for="group in duplicateGroups" :key="group.key" class="duplicate-group">
          <div class="group-heading">
            <div class="min-w-0">
              <div class="fw-bold text-truncate">{{ group.items[0].kodeErp || '(No ERP Code)' }}</div>
              <div class="small text-muted">{{ group.items[0].warna || '(No Color)' }} · {{ group.items[0].jenis || '(No Yarn Type)' }}</div>
            </div>
            <span class="duplicate-count">{{ group.items.length }} records</span>
          </div>

          <div v-for="(item, index) in group.items" :key="item.idUnik" class="duplicate-item">
            <div class="item-info">
              <div class="fw-semibold">{{ item.nama || 'Unnamed item' }}</div>
              <div class="small text-muted">ID: {{ item.idUnik }}</div>
              <div class="small">Stock: <b>{{ fmt(item.stok) }} Kg</b> · Opening: {{ fmt(item.stokAwal) }} Kg</div>
              <span v-if="index === 0" class="record-tag">Record pertama · cek sebagai master</span>
            </div>
            <button class="btn btn-sm btn-outline-danger flex-shrink-0"
               :disabled="index === 0 || deletingId === item.idUnik || Number(item.stok || 0) !== 0 || Number(item.stokAwal || 0) !== 0"
               :title="index === 0 ? 'Disimpan sebagai master utama' : (Number(item.stok || 0) !== 0 || Number(item.stokAwal || 0) !== 0 ? 'Stok harus nol sebelum dihapus' : 'Hapus item ini')"
              @click="hapusDuplikat(item)">
              <i :class="deletingId === item.idUnik ? 'fas fa-spinner fa-spin' : 'fas fa-trash-alt'"></i>
              <span class="ms-1">{{ deletingId === item.idUnik ? 'Deleting' : 'Delete' }}</span>
            </button>
          </div>
          <p class="small text-muted mb-0 mt-2">Penghapusan juga ditolak jika item mempunyai riwayat transaksi.</p>
        </article>
      </div>

      <footer class="duplicate-footer">
        <span class="small text-muted">Item dengan stok atau histori tidak akan dihapus.</span>
        <button class="btn btn-secondary" @click="$emit('close')">Close</button>
      </footer>
    </section>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'
import { dbStok, useStok } from '../../composables/useStok'

defineEmits(['close'])
const { hapusItemBaru } = useStok()
const deletingId = ref('')

const normalize = value => String(value ?? '').trim().replace(/\s+/g, ' ').toUpperCase()
const duplicateGroups = computed(() => {
  const groups = new Map()
  dbStok.value.forEach(item => {
    const erp = normalize(item.kodeErp)
    const color = normalize(item.warna)
    const yarn = normalize(item.jenis)
    if (!erp || !color || !yarn) return
    const key = [erp, color, yarn].join('¦')
    if (!groups.has(key)) groups.set(key, { key, items: [] })
    groups.get(key).items.push(item)
  })
  return Array.from(groups.values()).filter(group => group.items.length > 1)
})
const duplicateCount = computed(() => duplicateGroups.value.reduce((sum, group) => sum + group.items.length, 0))
const fmt = value => (Number(value) || 0).toLocaleString('id-ID', { maximumFractionDigits: 2 })

const hapusDuplikat = async item => {
  const result = await window.Swal.fire({
    title: 'Hapus item duplikat?',
    html: 'Item <b>' + (item.nama || '-') + '</b><br><small>' + (item.kodeErp || '') + ' · ' + (item.warna || '') + ' · ' + (item.jenis || '') + '</small>',
    text: 'Item hanya dapat dihapus jika stok awal, stok aktif, dan riwayat transaksinya kosong.',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonColor: '#dc2626',
    cancelButtonColor: '#64748b',
    confirmButtonText: 'Delete Item',
    cancelButtonText: 'Cancel'
  })
  if (!result.isConfirmed) return
  deletingId.value = item.idUnik
  try {
    await hapusItemBaru(item.idUnik)
    await window.Swal.fire({ icon: 'success', title: 'Item deleted', timer: 1300, showConfirmButton: false })
  } catch (error) {
    await window.Swal.fire('Cannot delete item', error.message, 'warning')
  } finally {
    deletingId.value = ''
  }
}
</script>

<style scoped>
.duplicate-backdrop{position:fixed;inset:0;z-index:1080;background:rgba(2,6,23,.65);backdrop-filter:blur(4px);display:flex;align-items:center;justify-content:center;padding:14px}
.duplicate-modal{width:100%;max-width:760px;max-height:90vh;background:var(--bg-card);color:var(--text-main);border:1px solid var(--border-color);border-radius:18px;display:flex;flex-direction:column;overflow:hidden;box-shadow:0 24px 70px rgba(0,0,0,.25)}
.duplicate-header,.duplicate-footer{padding:16px 20px;display:flex;align-items:center;justify-content:space-between;gap:12px;border-bottom:1px solid var(--border-color)}
.duplicate-footer{border-top:1px solid var(--border-color);border-bottom:0}
.btn-close-custom{border:0;background:var(--bg-main);color:var(--text-muted);border-radius:8px;width:34px;height:34px}
.duplicate-summary{display:flex;gap:12px;padding:12px 20px;background:var(--bg-main)}
.duplicate-summary>div{display:flex;flex-direction:column;min-width:120px}
.duplicate-summary strong{font-size:1.3rem}.duplicate-summary span{font-size:.75rem;color:var(--text-muted)}
.duplicate-content{padding:16px 20px;overflow:auto}
.duplicate-group{border:1px solid var(--border-color);border-radius:12px;padding:12px;margin-bottom:12px}
.group-heading,.duplicate-item{display:flex;align-items:center;justify-content:space-between;gap:12px}
.group-heading{padding-bottom:10px;border-bottom:1px solid var(--border-color)}
.duplicate-count,.record-tag{font-size:.7rem;font-weight:700;border-radius:7px;padding:4px 8px;background:rgba(245,158,11,.13);color:#d97706;white-space:nowrap}
.duplicate-item{padding:11px 0;border-bottom:1px solid var(--border-color)}
.duplicate-item:last-of-type{border-bottom:0}.item-info{min-width:0;overflow-wrap:anywhere}
.empty-duplicates{text-align:center;padding:44px 10px}.empty-duplicates>i{font-size:2.4rem}
@media(max-width:560px){.duplicate-backdrop{padding:7px;align-items:flex-end}.duplicate-modal{max-height:94vh;border-radius:16px}.duplicate-header,.duplicate-footer{padding:13px}.duplicate-content{padding:12px}.duplicate-item{align-items:flex-start}.duplicate-item .btn{font-size:.72rem;padding:6px}.duplicate-summary>div{min-width:0;flex:1}}
</style>
