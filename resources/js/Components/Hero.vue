<script setup lang="ts">
    import Button from '@/Components/Button.vue';
    import WhatsappIcon from '@/Components/WhatsappIcon.vue';
    import {
        DropletIcon,
        TruckIcon,
        ShieldCheckIcon,
        ClockIcon,
    } from 'lucide-vue-next';

    const number: number = 5491122334455;
</script>

<template>
    <section>
        <div class="px-6 py-16 md:px-12 lg:px-20 max-w-7xl mx-auto">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div>
                    <h1 class="font-poppins text-4xl sm:text-5xl font-bold text-slate-900 leading-tight">
                        Distribución de agua potable a domicilio en Buenos Aires
                    </h1>
                    <p class="mt-6 text-lg text-slate-600 max-w-xl">
                        Agua purificada y certificada para hogares y empresas. Entrega rápida y segura en GBA.
                    </p>
                    <div class="mt-8 flex flex-wrap items-center gap-4">
                        <Button as="a" href="#solicitud">
                            Solicitar agua
                        </Button>
                    </div>
                    <div class="mt-10 grid grid-cols-2 sm:grid-cols-4 gap-6 smtext-sm">
                        <div class="flex items-center gap-2">
                            <TruckIcon class="size-5 text-sky-600" />
                            <span>Entrega 24h</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <ShieldCheckIcon class="size-5 text-sky-600" />
                            <span>Certificación sanitaria</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <DropletIcon class="size-5 text-sky-600" />
                            <span>Agua purificada</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <ClockIcon class="size-5 text-sky-600" />
                            <span>Soporte continuo</span>
                        </div>
                    </div>
                    <div class="mt-10 grid grid-cols-2 sm:grid-cols-4 gap-6">
                        <div>
                            <p class="text-3xl font-bold text-sky-600">+12k</p>
                            <p class="text-sm text-slate-500">Entregas realizadas</p>
                        </div>
                        <div>
                            <p class="text-3xl font-bold text-sky-600">15+</p>
                            <p class="text-sm text-slate-500">Años de experiencia</p>
                        </div>
                        <div>
                            <p class="text-3xl font-bold text-sky-600">50+</p>
                            <p class="text-sm text-slate-500">Empresas clientes</p>
                        </div>
                        <div>
                            <p class="text-3xl font-bold text-sky-600">300+</p>
                            <p class="text-sm text-slate-500">Hogares clientes</p>
                        </div>
                    </div>
                    <p class="mt-6 text-xs text-slate-400">
                        Agua potable certificada según normas sanitarias vigentes.
                    </p>
                </div>
                <div class="relative">
                    <div class="bg-white shadow-xl rounded-2xl p-6 border border-sky-100 lg:max-w-md mx-auto">
                        <img src="/images/woman-boy-drinking.jpg" class="pb-4 mx-auto" />
                        <div class="flex items-center gap-4">
                            <div class="size-14 rounded-xl bg-sky-600 flex items-center justify-center">
                                <DropletIcon class="size-7 text-white" />
                            </div>
                            <div>
                                <p class="font-semibold text-slate-900">Pedido rápido</p>
                                <p class="text-sm text-slate-500">Entrega en menos de 24h</p>
                            </div>
                        </div>
                        <div class="mt-6 space-y-3">
                            <input
                                type="text"
                                placeholder="Dirección de entrega"
                                class="w-full border rounded-lg px-3 py-2 text-sm focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            />
                            <Button class="w-full">
                                Pedir ahora
                            </Button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="fixed bottom-4 right-4 md:hidden z-50">
            <Button
                :href="`https://wa.me/${number}`"
                class="px-4 py-3 !rounded-full shadow-lg font-semibold inline-flex items-center gap-2"
            >
                <WhatsappIcon class="size-5" />
                Pedir agua
            </Button>
        </div>
    </section>
</template>
