<script setup lang="ts">
    import { ref } from 'vue';
    import { Phone, MapPin, Mail, Briefcase, Home } from 'lucide-vue-next';
    import Button from '@/Components/Button.vue';
    import WhatsappIcon from '@/Components/WhatsappIcon.vue';

    const number = '5491123456789';
    const plan = ref<'familiar' | 'empresarial'>('familiar');

    const message = `Hola, quisiera contratar el plan ${plan.value} de entrega de agua. ¿Podrían indicarme disponibilidad, precios y pasos para la contratación?`;

    const form = ref({
        address: '',
        postal_code: '',
        email: '',
        plan: plan.value,
    });

    const submit = () => {
        // TODO
    };
</script>

<template>
    <section id="solicitud" class="py-28 bg-gradient-to-b from-white to-sky-50">
        <div class="max-w-7xl mx-auto px-6 md:px-12 lg:px-20 grid lg:grid-cols-2 gap-16 items-center">
            <div>
                <h2 class="font-poppins text-4xl font-bold text-slate-900 leading-tight">
                    Solicitar agua potable
                </h2>
                <p class="mt-6 text-lg text-slate-600 max-w-xl">
                    Contactanos en segundos. Elegí llamada, WhatsApp o completá el formulario.
                </p>
                <div class="mt-10 flex flex-wrap gap-4">
                    <a
                        :href="`tel:+${number}`"
                        class="hidden sm:inline-flex items-center gap-2 rounded-lg border border-slate-200 px-3 py-2 text-sm font-medium text-slate-700 hover:bg-slate-50"
                    >
                        <Phone class="size-4" />
                        Llamar
                    </a>
                    <Button as="a" :href="`https://wa.me/${number}?text=${message}`" class="!bg-green-700">
                        <span class="inline-flex items-center gap-2">
                            <WhatsappIcon class="size-4" />
                            WhatsApp
                        </span>
                    </Button>
                </div>
                <p class="mt-6 text-sm text-slate-500">
                    Respuesta en menos de 24h hábiles.
                </p>
            </div>
            <div class="relative">
                <div class="bg-white/80 backdrop-blur-xl border border-sky-100 shadow-2xl rounded-3xl p-10">
                    <h3 class="text-xl font-semibold text-slate-900">
                        Pedido mediante formulario
                    </h3>
                    <form @submit.prevent="submit" class="mt-8 grid gap-6">
                        <div class="relative">
                            <MapPin class="absolute left-3 top-3.5 size-5 text-slate-400" />
                            <input
                                v-model="form.address"
                                required
                                placeholder="Dirección de entrega"
                                class="pl-10 w-full rounded-xl border px-4 py-3 text-sm focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            />
                        </div>
                        <div class="relative">
                            <MapPin class="absolute left-3 top-3.5 size-5 text-slate-400" />
                            <input
                                v-model="form.postal_code"
                                required
                                placeholder="Código postal"
                                class="pl-10 w-full rounded-xl border px-4 py-3 text-sm focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            />
                        </div>
                        <div class="relative">
                            <Mail class="absolute left-3 top-3.5 size-5 text-slate-400" />
                            <input
                                v-model="form.email"
                                type="email"
                                required
                                placeholder="Correo electrónico"
                                class="pl-10 w-full rounded-xl border px-4 py-3 text-sm focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            />
                        </div>
                        <div class="grid grid-cols-2 gap-4">
                            <button
                                type="button"
                                @click="form.plan = 'familiar'"
                                :class="form.plan === 'familiar'
                                    ? 'border-sky-600 bg-sky-50'
                                    : 'border-slate-200'"
                                class="p-4 rounded-xl border text-left transition"
                            >
                                <div class="flex items-center gap-2">
                                    <Home class="size-5 text-sky-600" />
                                    <span class="font-medium text-gray-900">Familiar</span>
                                </div>
                            </button>
                            <button
                                type="button"
                                @click="form.plan = 'empresarial'"
                                :class="form.plan === 'empresarial'
                                    ? 'border-sky-600 bg-sky-50'
                                    : 'border-slate-200'"
                                class="p-4 rounded-xl border text-left transition"
                            >
                                <div class="flex items-center gap-2">
                                    <Briefcase class="size-5 text-sky-600" />
                                    <span class="font-medium text-gray-900">Empresarial</span>
                                </div>
                            </button>
                        </div>
                        <Button class="w-full py-3 text-lg">
                            <p class="mx-auto flex items-center gap-x-2">
                                Enviar solicitud
                            </p>
                        </Button>
                    </form>
                </div>
            </div>
        </div>
    </section>
</template>
