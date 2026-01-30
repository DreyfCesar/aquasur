<script setup lang="ts">
    import Link from '@/Components/Link.vue';
    import {
        PhoneIcon,
    } from 'lucide-vue-next';
    import WhatsappIcon from '@/Components/WhatsappIcon.vue';
    import Button from '@/Components/Button.vue';

    const number: number = 5491122334455;
    const message: string = 'Hola, quisiera solicitar el servicio.';
    const text: string = '?text=' + encodeURIComponent(message.trim());
</script>

<template>
    <header class="px-6 py-4 md:px-12 lg:px-20 border-b border-slate-100 space-y-6">
        <div class="flex items-center justify-between gap-6">
            <Link :href="route('home')">
                <span class="font-poppins text-3xl font-bold text-sky-600">
                    AquaSur
                </span>
            </Link>
            <div class="flex items-center gap-3">
                <Button as="a" :href="`https://wa.me/${number}${text}`">
                    <span class="inline-flex items-center gap-2">
                        <WhatsappIcon class="size-4" />
                        WhatsApp
                    </span>
                </Button>
                <a
                    :href="`tel:+${number}`"
                    class="hidden sm:inline-flex items-center gap-2 rounded-lg border border-slate-200 px-3 py-2 text-sm font-medium text-slate-700 hover:bg-slate-50"
                >
                    <PhoneIcon class="size-4" />
                    Llamar
                </a>
            </div>
        </div>
        <nav class="text-center flex justify-around">
            <ul class="font-poppins flex items-center gap-x-6 text-sm font-medium text-slate-700">
                <li><Link href="#" class="hover:text-sky-600">Servicios</Link></li>
                <li><Link href="#" class="hover:text-sky-600">Precios</Link></li>
                <li><Link href="#" class="hover:text-sky-600">Solicitud</Link></li>
                <li><Link href="#" class="hover:text-sky-600">Empresa</Link></li>
                <li><Link href="#" class="hover:text-sky-600">Contacto</Link></li>
            </ul>
        </nav>
    </header>
</template>
