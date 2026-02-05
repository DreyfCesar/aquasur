<script setup lang="ts">
    import { MapPin, Phone, Mail, Clock } from 'lucide-vue-next';
    import Button from '@/Components/Button.vue';
</script>

<template>
    <section id="contacto" class="bg-slate-50 py-24">
        <div class="max-w-7xl mx-auto px-6 md:px-12 lg:px-20">
            <div class="text-center max-w-2xl mx-auto">
                <h2 class="font-poppins text-3xl sm:text-4xl font-bold text-slate-900">
                    Contacto
                </h2>
                <p class="mt-4 text-lg text-slate-600">
                    Consultas comerciales, soporte y atención al cliente.
                </p>
            </div>
            <div class="mt-16 grid lg:grid-cols-2 gap-12">
                <div class="bg-white border border-slate-200 rounded-2xl p-8 shadow-sm space-y-6">
                    <div class="flex items-start gap-3">
                        <MapPin class="size-6 text-sky-600" />
                        <div>
                            <p class="font-medium text-slate-900">Dirección</p>
                            <p class="text-sm text-slate-500">
                                Gran Buenos Aires, Argentina
                            </p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3">
                        <Phone class="size-6 text-sky-600" />
                        <div>
                            <p class="font-medium text-slate-900">Teléfono</p>
                            <p class="text-sm text-slate-500">
                                +54 9 11 2233-4455
                            </p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3">
                        <Mail class="size-6 text-sky-600" />
                        <div>
                            <p class="font-medium text-slate-900">Correo electrónico</p>
                            <p class="text-sm text-slate-500">
                                contacto@aquasur.com.ar
                            </p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3">
                        <Clock class="size-6 text-sky-600" />
                        <div>
                            <p class="font-medium text-slate-900">Horario de atención</p>
                            <p class="text-sm text-slate-500">
                                Lunes a viernes, 9:00 a 18:00
                            </p>
                        </div>
                    </div>
                    <div class="mt-6 rounded-xl border border-slate-200 overflow-hidden">
                        <iframe
                            class="w-full h-64"
                            loading="lazy"
                            src="https://www.google.com/maps?q=Gran%20Buenos%20Aires&output=embed">
                        </iframe>
                    </div>
                </div>
                <div class="bg-white border border-slate-200 rounded-2xl p-8 shadow-sm">
                    <h3 class="text-lg font-semibold text-slate-900">
                        Enviar consulta
                    </h3>
                    <form class="mt-6 space-y-5">
                        <div>
                            <label class="block text-sm font-medium text-slate-700">
                                Nombre
                            </label>
                            <input
                                type="text"
                                placeholder="Tu nombre"
                                class="mt-1 w-full rounded-lg border px-4 py-2 focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            />
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-slate-700">
                                Correo electrónico
                            </label>
                            <input
                                type="email"
                                placeholder="correo@empresa.com"
                                class="mt-1 w-full rounded-lg border px-4 py-2 focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            />
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-slate-700">
                                Mensaje
                            </label>
                            <textarea
                                rows="4"
                                placeholder="Escriba su consulta..."
                                class="mt-1 w-full rounded-lg border px-4 py-2 focus:ring-2 focus:ring-sky-500 focus:outline-none"
                            ></textarea>
                        </div>
                        <Button class="w-full py-3 text-lg">
                            Enviar mensaje
                        </Button>
                        <p class="text-xs text-slate-400 text-center">
                            Responderemos a la brevedad durante horario comercial.
                        </p>
                    </form>
                </div>
            </div>
        </div>
    </section>
</template>
