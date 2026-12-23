# POSHAMOVERS MITRA CENTER — starter prototype

Landing page awal berbasis Next.js untuk uji deploy Netlify. Ini BELUM aplikasi operasional.

## Jalankan lokal
1. `npm install`
2. `npm run dev`

## Deploy
Hubungkan repository GitHub ini ke Netlify dan gunakan build command `npm run build`.

## Supabase
`supabase/schema.sql` adalah skema awal. RLS sudah aktif tanpa policy sehingga akses client tertutup secara default. Jangan masukkan data jamaah atau transaksi nyata sebelum autentikasi, policy RLS, validasi server-side, audit log, dan alur persetujuan diuji.

Jangan pernah mengekspos service-role key ke browser atau menyimpannya dalam variabel `NEXT_PUBLIC_*`.
