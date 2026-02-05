<script setup lang="ts">
    import {
        MapIcon,
        FactoryIcon,
        ClipboardCheckIcon,
        UsersIcon,
    } from 'lucide-vue-next';
</script>

<template>
    <section id="empresa" class="bg-white py-20">
        <div class="px-6 md:px-12 lg:px-20 max-w-7xl mx-auto">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div>
                    <h2 class="font-poppins text-3xl sm:text-4xl font-bold text-slate-900">
                        Sobre AquaSur
                    </h2>
                    <p class="mt-6 text-lg text-slate-600 max-w-xl">
                        AquaSur es una empresa dedicada a la distribución de agua potable purificada, con operación logística propia y cobertura en el Gran Buenos Aires.
                        Abastecemos hogares, oficinas, comercios e industrias con procesos controlados de calidad.
                    </p>
                    <div class="mt-10 space-y-6">
                        <div class="flex items-start gap-3">
                            <FactoryIcon class="size-6 text-sky-600" />
                            <div>
                                <p class="font-medium text-slate-900">Infraestructura operativa</p>
                                <p class="text-sm text-slate-500">
                                    Planta de tratamiento, depósitos y flota propia de distribución.
                                </p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3">
                            <ClipboardCheckIcon class="size-6 text-sky-600" />
                            <div>
                                <p class="font-medium text-slate-900">Control de calidad</p>
                                <p class="text-sm text-slate-500">
                                    Procesos de filtración, análisis microbiológico y trazabilidad.
                                </p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3">
                            <MapIcon class="size-6 text-sky-600" />
                            <div>
                                <p class="font-medium text-slate-900">Cobertura regional</p>
                                <p class="text-sm text-slate-500">
                                    Servicio en zonas urbanas y periurbanas del GBA.
                                </p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3">
                            <UsersIcon class="size-6 text-sky-600" />
                            <div>
                                <p class="font-medium text-slate-900">Clientes residenciales y corporativos</p>
                                <p class="text-sm text-slate-500">
                                    Soluciones adaptadas a consumo doméstico y empresarial.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="bg-sky-50 border border-sky-100 rounded-2xl p-8">
                    <h3 class="font-semibold text-lg text-slate-900">
                        Operación y cumplimiento
                    </h3>
                    <ul class="mt-6 space-y-4 text-sm text-slate-700">
                        <li>• Procesos alineados a normativas sanitarias vigentes.</li>
                        <li>• Monitoreo periódico de calidad del agua.</li>
                        <li>• Rutas programadas y logística optimizada.</li>
                        <li>• Soporte comercial y atención al cliente.</li>
                    </ul>
                    <p class="mt-6 text-xs text-slate-500">
                        AquaSur opera bajo estándares de potabilidad y buenas prácticas de distribución.
                    </p>
                </div>
            </div>
        </div>
    </section>
</template>
