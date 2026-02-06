<script setup lang="ts">
    import { usePage } from '@inertiajs/vue3';
    import { LayoutDashboard, FileText, DollarSign, Settings, Share2, LogOut } from 'lucide-vue-next';
    import Link from '@/Components/Link.vue';

    const page = usePage();
    const user = page.props.auth?.user;
</script>

<template>
    <div class="min-h-screen bg-slate-50 flex">
        <aside class="w-64 bg-white border-r border-slate-200 flex flex-col">
            <div class="px-6 py-4 border-b border-slate-200">
                <Link href="/" class="text-xl font-bold text-sky-600 font-poppins">
                    AquaSur Admin
                </Link>
            </div>
            <nav class="flex-1 px-3 py-6 space-y-1 text-sm font-medium">
                <Link
                    href="/dashboard"
                    class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-sky-50 text-slate-700"
                >
                    <LayoutDashboard class="size-4" />
                    Overview
                </Link>
                <Link
                    href="/dashboard/requests"
                    class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-sky-50 text-slate-700"
                >
                    <FileText class="size-4" />
                    Solicitudes
                </Link>
                <Link
                    href="/dashboard/prices"
                    class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-sky-50 text-slate-700"
                >
                    <DollarSign class="size-4" />
                    Precios
                </Link>
                <Link
                    href="/dashboard/socials"
                    class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-sky-50 text-slate-700"
                >
                    <Share2 class="size-4" />
                    Redes sociales
                </Link>
                <Link
                    href="/dashboard/landing"
                    class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-sky-50 text-slate-700"
                >
                    <Settings class="size-4" />
                    Landing settings
                </Link>
            </nav>
            <div class="px-3 py-4 border-t border-slate-200">
                <Link
                    href="/logout"
                    method="post"
                    as="button"
                    class="w-full flex items-center gap-3 px-3 py-2 rounded-lg text-sm text-slate-700 hover:bg-red-50 hover:text-red-600"
                >
                    <LogOut class="size-4" />
                    Salir
                </Link>
            </div>
        </aside>
        <div class="flex-1 flex flex-col">
            <header class="bg-white border-b border-slate-200 px-6 py-4 flex items-center justify-between">
                <slot name="header">
                    <h1 class="text-lg font-semibold text-slate-900">
                        Dashboard
                    </h1>
                </slot>
                <div class="flex items-center gap-3 text-sm text-slate-600">
                    <span>{{ user?.name }}</span>
                    <div class="size-8 rounded-full bg-sky-600 text-white flex items-center justify-center text-xs font-semibold">
                        {{ user?.name?.charAt(0) }}
                    </div>
                </div>
            </header>
            <main class="flex-1 p-6">
                <slot />
            </main>
        </div>
    </div>
</template>
