<script setup lang="ts">
    import { MapPin, Phone, Mail, Droplet } from 'lucide-vue-next';
    import Button from '@/Components/Button.vue';
</script>

<template>
    <footer class="bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-6 md:px-12 lg:px-20 py-16">

            <div class="grid gap-12 lg:grid-cols-4">

                <!-- Brand -->
                <div class="space-y-4">
                    <div class="flex items-center gap-2 text-slate-900 font-semibold text-lg">
                        <Droplet class="size-6 text-sky-600" />
                        <span>AquaSur</span>
                    </div>
                    <p class="text-sm text-slate-600 max-w-xs">
                        Distribución de agua potable purificada para hogares y empresas en Gran Buenos Aires.
                    </p>
                </div>

                <!-- Navigation -->
                <div>
                    <p class="font-medium text-slate-900">Secciones</p>
                    <ul class="mt-4 space-y-2 text-sm text-slate-600">
                        <li><a href="#planes" class="hover:text-sky-600">Planes</a></li>
                        <li><a href="#empresa" class="hover:text-sky-600">Empresa</a></li>
                        <li><a href="#solicitud" class="hover:text-sky-600">Solicitud</a></li>
                        <li><a href="#contacto" class="hover:text-sky-600">Contacto</a></li>
                    </ul>
                </div>

                <!-- Contact -->
                <div>
                    <p class="font-medium text-slate-900">Contacto</p>
                    <ul class="mt-4 space-y-3 text-sm text-slate-600">
                        <li class="flex items-center gap-2">
                            <Phone class="size-4 text-sky-600" />
                            +54 9 11 2233-4455
                        </li>
                        <li class="flex items-center gap-2">
                            <Mail class="size-4 text-sky-600" />
                            contacto@aquasur.com.ar
                        </li>
                        <li class="flex items-center gap-2">
                            <MapPin class="size-4 text-sky-600" />
                            Gran Buenos Aires, Argentina
                        </li>
                    </ul>
                </div>

                <!-- CTA -->
                <div class="space-y-4">
                    <p class="font-medium text-slate-900">Pedido rápido</p>
                    <p class="text-sm text-slate-600">
                        Solicite agua potable para su hogar o empresa.
                    </p>
                    <Button as="a" href="#solicitud" class="w-full">
                        Solicitar agua
                    </Button>
                </div>
            </div>

            <!-- Bottom bar -->
            <div class="mt-12 pt-6 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-500">
                <p>
                    © {{ new Date().getFullYear() }} AquaSur. Todos los derechos reservados.
                </p>

                <div class="flex items-center gap-4">
                    <a href="#" class="hover:text-sky-600">Términos</a>
                    <a href="#" class="hover:text-sky-600">Privacidad</a>
                </div>
            </div>

        </div>
    </footer>
</template>
