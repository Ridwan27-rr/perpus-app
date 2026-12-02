<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { useForm } from '@inertiajs/vue3';

const props = defineProps({
    book: Object,
});

const form = useForm({
    kode_buku: props.book.kode_buku,
    judul: props.book.judul,
    pengarang: props.book.pengarang,
    penerbit: props.book.penerbit,
    tahun: props.book.tahun,
    stok: props.book.stok,
});

function submit() {
    form.put(route('books.update', props.book.id));
}
</script>

<template>
    <AuthenticatedLayout>
        <div class="p-6 max-w-xl">
            <h1 class="text-2xl font-bold mb-4">Edit Buku</h1>

            <form @submit.prevent="submit" class="bg-white rounded-lg shadow p-6 space-y-2">
                <label class="block font-medium">Kode Buku</label>
                <input v-model="form.kode_buku" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.kode_buku" class="block text-red-600 text-sm">{{ form.errors.kode_buku }}</span>

                <label class="block font-medium">Judul</label>
                <input v-model="form.judul" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.judul" class="block text-red-600 text-sm">{{ form.errors.judul }}</span>

                <label class="block font-medium">Pengarang</label>
                <input v-model="form.pengarang" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.pengarang" class="block text-red-600 text-sm">{{ form.errors.pengarang }}</span>

                <label class="block font-medium">Penerbit</label>
                <input v-model="form.penerbit" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.penerbit" class="block text-red-600 text-sm">{{ form.errors.penerbit }}</span>

                <label class="block font-medium">Tahun</label>
                <input v-model="form.tahun" type="text" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.tahun" class="block text-red-600 text-sm">{{ form.errors.tahun }}</span>

                <label class="block font-medium">Stok</label>
                <input v-model="form.stok" type="number" class="w-full border-gray-300 rounded">
                <span v-if="form.errors.stok" class="block text-red-600 text-sm">{{ form.errors.stok }}</span>

                <button type="submit" class="bg-indigo-700 text-white px-4 py-2 rounded">Simpan Perubahan</button>
            </form>
        </div>
    </AuthenticatedLayout>
</template>