<script setup lang="ts">
import { Head } from '@inertiajs/vue3';
import { useForm } from "@inertiajs/vue3";
import { route } from 'ziggy-js';

import Button from '@/components/ui/button/Button.vue';
import Input from '@/components/ui/input/Input.vue';
import Label from '@/components/ui/label/Label.vue';



interface Product {
    id: number,
    name: string,
    description: string,
    price: number
}
const props = defineProps<{product: Product}>();

const form = useForm({
    name: props.product.name,
    price: props.product.price,
    description: props.product.description,
});

const handleSubmit = () => {
    form.put(`/products/${props.product.id}`);
};


</script>

<template>

    <Head title="Edit a Product" />

    <div class="flex h-full flex-1 flex-col overflow-x-auto rounded-xl p-4" :breadcrumbs="[ {
                title: 'Edit a Product',
                href: `/products/${props.product.id}/edit`,
            },
        ]">
        <form class="w-4/12 space-y-4" @submit.prevent="handleSubmit">
            <div class="space-y-2">
                <Label for="Product Name">Product Name</Label>
                <Input type="text" placeholder="Name" v-model="form.name" />
                <div v-if="form.errors.name" class="text-sm text-red-600"> {{ form.errors.name }} </div>
            </div>
            <div class="space-y-2">
                <Label for="Product Price">Price</Label>
                <Input type="number" placeholder="Price" v-model="form.price" />
                <div v-if="form.errors.price" class="text-sm text-red-600"> {{ form.errors.price }} </div>
            </div>
            <div class="space-y-2">
                <Label for="Product Description">Product Description</Label>
                <Input type="text" placeholder="Description" v-model="form.description" />
                <div v-if="form.errors.description" class="text-sm text-red-600">  {{ form.errors.description }} </div>
            </div>
            <Button type="submit" :disabled="form.processing">Edit Product</Button>
        </form>
    </div>
</template>
