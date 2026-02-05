<script setup lang="ts">
    import Header from '@/Layouts/Header.vue';
    import Hero from '@/Components/Hero.vue';
    import Services from '@/Components/Services.vue';
    import Prices from '@/Components/Prices.vue';
    import Request from '@/Components/Request.vue';
    import Company from '@/Components/Company.vue';
    import Contact from '@/Components/Contact.vue';
    import Footer from '@/Components/Footer.vue';
</script>

<template>
    <div class="bg-gradient-to-b from-sky-50 to-white">
        <div class="lg:max-w-7xl mx-auto space-y-8">
            <Header />
            <Hero />
            <Services />
            <Prices />
            <Request />
            <Company />
            <Contact />
            <Footer />
        </div>
    </div>
</template>
