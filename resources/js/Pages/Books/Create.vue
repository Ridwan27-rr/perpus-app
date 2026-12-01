<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { useForm } from '@inertiajs/vue3';

// useForm membuat sebuah objek form yang otomatis mengelola nilai input dan pesan error
const form = useForm({
    kode_buku: '',
    judul: '',
    pengarang: '',
    penerbit: '',
    tahun: '',
    stok: 0,
});

// Dipanggil ketika tombol submit diklik
function submit() {
    // Mengirim data form ke route books.store, yaitu method store() pada BookController (Langkah 5)
    form.post(route('books.store'));
}
</script>

<template>
    <AuthenticatedLayout>
        <div class="p-6 max-w-xl">
            <h1 class="text-2xl font-bold mb-4">Tambah Buku</h1>

            <form @submit.prevent="submit" class="bg-white rounded-lg shadow p-6 space-y-2">
                <!-- @submit.prevent mencegah form reload halaman, lalu menjalankan function submit() -->

                <label class="block font-medium">Kode Buku</label>
                <input v-model="form.kode_buku" type="text" class="w-full border-gray-300 rounded">
                <!-- Menampilkan pesan error dari validasi Laravel jika ada -->
                <span v-if="form.errors.kode_buku" class="block text-red-600 text-sm">{{ form.errors.kode_buku }}</span>

                <label class="block font-medium">Judul</label>
                <input v-model="form.judul" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.judul" class="block text-red-600 text-sm">{{ form.errors.judul }}</span>

                <label class="block font-medium">Pengarang</label>
                <input v-model="form.pengarang" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.pengarang" class="block text-red-600 text-sm">{{ form.errors.pengarang }}</span>

                <label class="block font-medium">Penerbit</label>
                <input v-model="form.penerbit" type="text" class="w-full border-gray-300 rounded">

                <label class="block font-medium">Tahun</label>
                <input v-model="form.tahun" type="text" class="w-full border-gray-300 rounded">

                <label class="block font-medium">Stok</label>
                <input v-model="form.stok" type="number" class="w-full border-gray-300 rounded">
                <input v-model="form.stok" type="number" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.stok" class="block text-red-600 text-sm">{{ form.errors.stok }}</span>

                <button type="submit" class="bg-indigo-700 text-white px-4 py-2 rounded">Simpan</button>
            </form>
        </div>
    </AuthenticatedLayout>
</template>