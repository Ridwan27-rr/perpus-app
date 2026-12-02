<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Link, router } from '@inertiajs/vue3';
import { ref } from 'vue';

const props = defineProps({
    books: Object,
    search: String,
});

const keyword = ref(props.search);

function cari() {
    router.get('/books', { search: keyword.value });
}

function hapus(id) {
    if (confirm('Yakin ingin menghapus buku ini?')) {
        router.delete(route('books.destroy', id));
    }
}
</script>

<template>
    <AuthenticatedLayout>
        <div class="p-6">
            <h1 class="text-2xl font-bold mb-4">Data Buku</h1>

            <div v-if="$page.props.flash.success" class="bg-green-100 text-green-800 p-3 rounded mb-4">
                {{ $page.props.flash.success }}
            </div>
            <div v-if="$page.props.flash.error" class="bg-red-100 text-red-800 p-3 rounded mb-4">
                {{ $page.props.flash.error }}
            </div>

            <Link href="/books/create" class="inline-block bg-indigo-700 text-white px-4 py-2 rounded mb-4">+ Tambah
                Buku</Link>

            <table class="w-full text-left bg-white shadow">
                <thead class="bg-gray-200">
                    <tr>
                        <th class="px-4 py-3">Kode</th>
                        <th class="px-4 py-3">Judul</th>
                        <th class="px-4 py-3">Pengarang</th>
                        <th class="px-4 py-3">Tahun</th>
                        <th class="px-4 py-3">Stok</th>
                        <th class="px-4 py-3">Aksi</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="book in books.data" :key="book.id" class="border-t">
                        <td class="px-4 py-3">{{ book.kode_buku }}</td>
                        <td class="px-4 py-3">{{ book.judul }}</td>
                        <td class="px-4 py-3">{{ book.pengarang }}</td>
                        <td class="px-4 py-3">{{ book.tahun ?? '-' }}</td>
                        <td class="px-4 py-3">{{ book.stok }}</td>
                        <td class="px-4 py-3 space-x-3">
                            <Link :href="`/books/${book.id}/edit`" class="text-indigo-700">Edit</Link>
                            <button @click="hapus(book.id)" class="text-red-600">Hapus</button>
                        </td>
                    </tr>
                </tbody>
            </table>

            <div class="flex gap-4 mt-4">
                <Link v-if="books.prev_page_url" :href="books.prev_page_url">Sebelumnya</Link>
                <span>Halaman {{ books.current_page }} dari {{ books.last_page }}</span>
                <Link v-if="books.next_page_url" :href="books.next_page_url">Berikutnya</Link>
            </div>
        </div>
    </AuthenticatedLayout>
</template>