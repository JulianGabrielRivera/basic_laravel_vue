<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import Input from '@/components/ui/input/Input.vue';
import Label from '@/components/ui/label/Label.vue';
import AppLayout from '@/layouts/AppLayout.vue';
import products from '@/routes/products';
import { Head, useForm } from '@inertiajs/vue3';

interface Product {
    id: number;
    name: string;
    price: number;
    description: string;
}
const props = defineProps<{ product: Product }>();
const form = useForm({
    name: props.product.name,
    price: props.product.price,
    description: props.product.description,
});

const handleSubmit = () => {
    console.log(form);
    // Use the Wayfinder-generated route
    form.put(products.update(props.product).url);
};
</script>

<template>
    <Head title="Edit a Product" />

    <AppLayout
        :breadcrumbs="[
            {
                title: 'Edit a Product',
                href: `/products/${props.product.id}/edit`,
            },
        ]"
    >
        <div class="p-4">
            <form @submit.prevent="handleSubmit" class="w-8/12 space-y-4">
                <div class="space-y-2">
                    <Label for="product-name">Name</Label>
                    <Input
                        v-model="form.name"
                        id="product-name"
                        name="product-name"
                        type="text"
                        placeholder="Enter product name"
                        class="mt-1 block w-full"
                    />
                    <div class="text-sm text-red-600" v-if="form.errors.name">
                        {{ form.errors.name }}
                    </div>
                </div>
                <div class="space-y-2">
                    <Label for="price-name">Price</Label>
                    <Input
                        v-model="form.price"
                        id="price-name"
                        name="price-name"
                        type="number"
                        placeholder="Price"
                        class="mt-1 block w-full"
                    />
                    <div class="text-sm text-red-600" v-if="form.errors.price">
                        {{ form.errors.price }}
                    </div>
                </div>
                <div class="space-y-2">
                    <Label for="Product description">Description</Label>
                    <Input
                        v-model="form.description"
                        id="product-description"
                        name="product-description"
                        type="text"
                        placeholder="Description"
                        class="mt-1 block w-full"
                    />
                    <div
                        class="text-sm text-red-600"
                        v-if="form.errors.description"
                    >
                        {{ form.errors.description }}
                    </div>
                </div>
                <Button type="submit" :disabled="form.processing"
                    >Edit a Product</Button
                >
            </form>
        </div>
    </AppLayout>
</template>
