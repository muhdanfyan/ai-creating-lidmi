# Catatan Perubahan — SiRangkul

## Perubahan: Skip Komite, Langsung ke Bendahara

**Tanggal:** 10 Juli 2026
**Alasan:** Permintaan dari kesekretariatan komite — tidak perlu verifikasi komite, proposal langsung ke bendahara setelah di-approve Kepala Madrasah.

## File

`/home/sirangkul/api/app/Http/Controllers/ProposalController.php`

## Yang Diubah

Di fungsi `approve()`, blok setelah Kepala Madrasah approve:

### Sebelum:
```php
// ✅ AUTO FINAL APPROVE if not requires committee
if (!$proposal->requires_committee_approval) {
    // Auto transition to final_approved
    $proposal->status = Proposal::STATUS_FINAL_APPROVED;
    $proposal->final_approved_at = now();
    $proposal->final_approved_by = $user->id;
    $nextStep = 'Payment processing';
    $nextApprover = 'Bendahara';
} else {
    // Requires committee approval
    $proposal->status = Proposal::STATUS_APPROVED;
    $nextStep = 'Committee approval';
    $nextApprover = 'Komite Madrasah';
}
```

### Sesudah:
```php
// Langsung ke bendahara, skip komite
$proposal->status = Proposal::STATUS_FINAL_APPROVED;
$proposal->final_approved_at = now();
$proposal->final_approved_by = $user->id;
$nextStep = "Payment processing";
$nextApprover = "Bendahara";
```

## Efek

- **Flow baru:** Pengusul → Submit → Verifikator → Kepala Madrasah (approve) → **Langsung Bendahara**
- **Flow lama:** Pengusul → Submit → Verifikator → Kepala Madrasah → Komite → Bendahara
- ✅ Komite tidak perlu verifikasi lagi
- ✅ Bendahara langsung proses setelah Kepala Madrasah approve
- ✅ Syntax PHP valid (no errors)
- ✅ Backup tersimpan: `ProposalController.php.backup-20260710`

## Catatan

Fungsi `finalApprove()` dan role `komite_madrasah` tetap ada di kode — cuma tidak dipakai di alur utama. Jika suatu saat komite diperlukan lagi, tinggal balikkan perubahan ini.
