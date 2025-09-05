<script setup lang="ts">
import { Services } from '../datas/services';
import Button from '../ui/button/Button.vue';
</script>

<template>
    <div class="flex flex-col gap-6 bg-slate-700 ">
        <div class="flex flex-col gap-1 text-white">
            <h2 class="text-lg font-semibold">Rent Phone Number </h2>
            <p class="text-sm font-medium opacity-80">Choose your service.</p>
        </div>

        <!-- parent flex with gap -->
        <section class="flex flex-col gap-6">
            <div v-for="service in Services" :key="service.name" class="flex items-center gap-2 justify-between">
                <div class="flex items-center gap-4">
                    <img :src="service.icon" :alt="service.name" width="30" height="30" />
                    <span class="text-sm font-medium text-white/80">{{ service.name }}</span>
                </div>
             <Button variant="secondary" size="sm">
                Buy Now
             </Button>
            </div>

        </section>
    </div>
</template>
