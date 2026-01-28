<script setup lang="ts">
    import Link from '@/Components/Link.vue';
</script>

<template>
    <div class="px-6 py-4 md:px-12 lg:px-20 flex items-center justify-between">
        <div>
            <Link :href="route('home')">
                <span class="font-poppins text-2xl font-bold text-sky-600">
                    AquaSur
                </span>
            </Link>
        </div>
        <div>
            <nav>
                <ul class="font-poppins font-semibold text-blue-700 text-sm flex items-center gap-x-4">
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
