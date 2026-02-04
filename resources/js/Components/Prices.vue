<script setup lang="ts">
    import { ref } from 'vue';
    import Button from '@/Components/Button.vue';

    const mode = ref<'hogar' | 'empresa'>('hogar');

    type InfoData = {
        plan: string,
        price: number,
        image: string,
        items: string[],
        note?: string,
    };

    const data: Record<'hogar' | 'empresa', InfoData> = {
        hogar: {
            plan: 'familiar',
            price: 4500,
            image: '/images/water-delivery-home.jpg',
            items: [
                'Entrega semanal',
                'Facturación al momento o mensual',
                'Dispenser de agua gratuito',
            ],
        },
        empresa: {
            plan: 'empresarial',
            price: 3800,
            image: '/images/truck-delivery.jpg',
            items: [
                'Entrega diaria o bajo demanda',
                'Facturación mensual',
                'Prioridad de entrega',
            ],
            note: 'Plan disponible con un mínimo de cinco bidones por entrega',
        },
    };
</script>

<template>
    <section id="precios" class="relative py-24 bg-gradient-to-b from-white to-sky-50">
        <div class="px-6 md:px-12 lg:px-20 max-w-6xl mx-auto">
            <div class="text-center max-w-2xl mx-auto">
                <h2 class="font-poppins text-4xl font-bold text-slate-900">
                    Precios por bidón
                </h2>
                <p class="mt-4 text-lg text-slate-600">
                    Planes flexibles para hogares y empresas en todo GBA
                </p>
            </div>
            <div class="mt-10 flex justify-center">
                <div class="bg-white border shadow-sm rounded-full p-1 flex">
                    <button
                        @click="mode = 'hogar'"
                        :class="mode === 'hogar' ? 'bg-sky-600 text-white' : 'text-slate-600'"
                        class="px-6 py-2 rounded-full text-sm font-medium transition"
                    >
                        Hogar
                    </button>
                    <button
                        @click="mode = 'empresa'"
                        :class="mode === 'empresa' ? 'bg-sky-600 text-white' : 'text-slate-600'"
                        class="px-6 py-2 rounded-full text-sm font-medium transition"
                    >
                        Empresa
                    </button>
                </div>
            </div>
            <div class="mt-14 bg-white border border-sky-100 shadow-xl rounded-3xl p-10 grid md:grid-cols-2 gap-12 items-center">
                <div>
                    <p class="text-sm uppercase tracking-wide text-sky-600 font-semibold">
                        Plan {{ data[mode].plan }}
                    </p>
                    <div class="mt-4 flex items-end gap-2">
                        <span class="text-5xl font-bold text-slate-900">
                            ${{ data[mode].price }}
                        </span>
                        <span class="text-slate-500 text-lg">/ bidón</span>
                    </div>
                    <p class="mt-4 text-slate-600">
                        Precio fijo con entrega programada.
                    </p>
                    <ul class="mt-6 space-y-3 text-sm text-slate-700">
                        <li v-for="item in data[mode].items">✔ {{ item }}</li>
                    </ul>
                </div>
                <div class="rounded-2xl overflow-hidden">
                    <img :src="data[mode].image" />
                    <p v-if="data[mode].note" class="mt-8 text-center text-xs text-slate-400">
                        * {{ data[mode].note }}
                    </p>
                </div>
            </div>
            <p class="mt-8 text-center text-xs text-slate-400">
                * Los precios pueden variar según ubicación y volumen de compra.
            </p>
        </div>
    </section>
</template>
