<script setup lang="ts">
    import Link from '@/Components/Link.vue';
</script>

<template>
    <div class="px-6 py-4 md:px-12 lg:px-20 flex max-sm:flex-col max-sm:gap-y-6 lg:items-center md:justify-between">
        <div>
            <Link :href="route('home')">
                <span class="font-poppins text-3xl font-bold text-sky-600">
                    AquaSur
                </span>
            </Link>
        </div>
        <div>
            <nav>
                <ul class="font-poppins flex items-center gap-x-4 gap-y-2 flex-wrap">
                    <li>
                        <Link href="#">
                            Servicios
                        </Link>
                    </li>
                    <li>
                        <Link href="#">
                            Precios
                        </Link>
                    </li>
                    <li>
                        <Link href="#">
                            Solicitud
                        </Link>
                    </li>
                    <li>
                        <Link href="#">
                            Empresa
                        </Link>
                    </li>
                    <li>
                        <Link href="#">
                            Contacto
                        </Link>
                    </li>
                </ul>
            </nav>
        </div>
    </div>
</template>
