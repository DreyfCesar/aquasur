<script setup lang="ts">
    import DashboardLayout from '@/Layouts/DashboardLayout.vue';
</script>

<template>
    <DashboardLayout>
        <template #header>
            <h1 class="text-lg font-semibold text-slate-900">
                Overview
            </h1>
        </template>
        <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
            <div class="bg-white p-6 rounded-xl border border-slate-200">
                <p class="text-sm text-slate-500">Solicitudes hoy</p>
                <p class="text-2xl font-bold text-slate-900">12</p>
            </div>
        </div>
    </DashboardLayout>
</template>
