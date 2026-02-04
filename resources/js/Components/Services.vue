<script setup lang="ts">
    import FeaturedCard from '@/Components/FeaturedCard.vue';
    import Button from '@/Components/Button.vue';
</script>

<template>
    <section id="servicios" class="bg-white py-20">
        <div class="px-6 md:px-12 lg:px-20 max-w-7xl mx-auto">
            <div class="text-center max-w-2xl mx-auto">
                <h2 class="font-poppins text-3xl sm:text-4xl font-bold text-slate-900">
                    Nuestros servicios
                </h2>
                <p class="mt-4 text-slate-600 text-lg">
                    Soluciones de agua potable para hogares y empresas en todo GBA.
                </p>
            </div>
            <div class="mt-14 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
                <!-- Card 1 -->
                <FeaturedCard
                    icon="images/water-delivery-home.jpg"
                    title="Entrega a domicilio"
                    description="Distribución rápida de bidones y packs de agua directamente en tu hogar."
                />
                <FeaturedCard
                    icon="images/water-delivery.jpg"
                    title="Agua para empresas"
                    description="Planes corporativos para oficinas, industrias y comercios."
                />
                <FeaturedCard
                    icon="images/man-with-dispenser.jpg"
                    title="Dispensers y bidones"
                    description="Venta y alquiler de dispensers con mantenimiento incluido."
                />
                <FeaturedCard
                    icon="images/truck-delivery.jpg"
                    title="Entrega programada"
                    description="Suscripciones semanales o mensuales sin preocuparte por pedidos."
                />
            </div>
            <div class="mt-14 text-center">
                <Button as="a" href="#solicitud" class="px-8 py-3 text-lg">
                    Solicitar servicio
                </Button>
            </div>
        </div>
    </section>
</template>
