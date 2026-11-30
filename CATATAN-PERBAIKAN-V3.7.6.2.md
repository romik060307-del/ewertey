# YMOR V3.7.6.2 — Build Fix

## Perbaikan
- Menambahkan import `androidx.compose.foundation.clickable` pada `androidApp/src/main/kotlin/com/metrolist/android/ui/screens/SettingsScreen.kt`.
- Import tersebut diperlukan karena file memakai `Modifier.clickable` pada bar pintasan di layar Kamu.

## Batas perubahan
- Hanya satu baris import yang ditambahkan pada satu file Kotlin.
- Tidak ada file fitur lain yang diubah atau dihapus.
- Resolver, URL, antrean, pemutar musik, Video Editor, Poster Editor, tema, dan workflow build dipertahankan.

## Status pengujian
- Struktur ZIP sumber dan paket manual diperiksa.
- Build Gradle belum dijalankan ulang setelah patch ini; konfirmasi akhir tetap melalui GitHub Actions.
