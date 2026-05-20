<script setup lang="ts">
import { Head, Link, router } from '@inertiajs/vue3';
import { usePage } from "@inertiajs/vue3";
import {
    Alert,
    AlertDescription,
    AlertTitle,
} from "@/components/ui/alert";
import Button from '@/components/ui/button/Button.vue';
import {
    Table,
    TableBody,
    TableCaption,
    TableCell,
    TableHead,
    TableHeader,
    TableRow,
} from '@/components/ui/table'


const page = usePage();
interface Product {
    id: number,
    name: string,
    price: number,
    description: string
};
interface Props{
    products: Product[];
};

const props = defineProps<Props>();

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Products',
                href: '/products',
            },
        ],
    },
});

const handleDelete = (id: number) => {
    if (confirm("Do you want to delete?")) {
        router.delete(`/products/${id}`);
    }
}
</script>

<template>

    <Head title="Products" />

    <div class="flex h-full flex-1 flex-col overflow-x-auto rounded-xl p-4">
        <div>
            <Alert v-if="page.props.flash?.message">
                <InfoIcon />
                <AlertTitle>Heads up!</AlertTitle>
                <AlertDescription>
                    {{ page.props.flash?.message }}
                </AlertDescription>
            </Alert>
        </div>
        <div class="p-4">
            <Link :href="route('products.create')">
                <Button>Create Product</Button>
            </Link>
        </div>

        <div class="p-4">
            <Table>
                <TableCaption>A list of your recent products.</TableCaption>
                <TableHeader>
                    <TableRow>
                        <TableHead class="w-[100px]">
                            Product Name
                        </TableHead>
                         <TableHead class="text-right">
                            Price
                        </TableHead>
                        <TableHead>Description</TableHead>
                        <TableCell class="text-center">
                            Action
                        </TableCell>
                    </TableRow>
                </TableHeader>
                <TableBody>
                    <TableRow v-for="product in props.products" :key="product.id">
                        <TableHead class="w-[100px]">
                            {{ product.name }}
                        </TableHead>
                         <TableHead class="text-right">
                            {{ product.price }}
                        </TableHead>
                        <TableHead>{{ product.description }}</TableHead>
                        <TableCell class="text-center space-x-2">
                            <Link :href="route('products.edit', {id: product.id})"><Button class="bg-slate-600">Edit</Button></Link>
                            <Link @click="handleDelete(product.id)"><Button class="bg-red-600">Delete</Button></Link>
                        </TableCell>
                    </TableRow>
                </TableBody>
            </Table>
        </div>
    </div>
</template>
