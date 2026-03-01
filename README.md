# Sistem Informasi Manajemen Tugas Mahasiswa (SIMTAM)

## Deskripsi
Project ini dibuat untuk memenuhi tugas UTS PPL.

## Gantt Chart

mermaid
gantt
    title Timeline Project SIMTAM
    dateFormat  YYYY-MM-DD
    section Perencanaan
    Identifikasi Kebutuhan      :a1, 2024-10-20, 4d
    Perencanaan Project         :a2, after a1, 3d

    section Analisis & Desain
    Analisis Sistem             :b1, after a2, 5d
    Desain Sistem               :b2, after b1, 5d

    section Implementasi
    Backend Development         :c1, after b2, 7d
    Frontend Development        :c2, after c1, 7d

    section Testing & Deployment
    Testing                     :d1, after c2, 4d
    Deployment                  :d2, after d1, 2d
