<script setup lang="ts">
import ScrollArea from '../ui/scroll-area/ScrollArea.vue';

// Example data (replace with your real source)
const services = [
  { id: 1, name: "Gmail", icon: "/icons/service-a.png", message: "Verification code sent." },
  { id: 2, name: "Discord", icon: "/icons/service-b.png", message: "Pending verification." },
  { id: 3, name: "Microsoft", icon: "/icons/service-c.png", message: "Failed to deliver." },
];
</script>

<template>
  <div class="flex flex-col gap-2 ">
    <h2 class="font-semibold opacity-80">Your SmsVerificationContainer</h2>

    <!-- Scrollable list -->
    <ScrollArea class="h-[200px] w-full flex ">
      <div class="flex flex-col gap-2  ">
        <div
          v-for="service in services"
          :key="service.id"
          class="flex flex-col gap-2 border-b py-1"
        >
          <!-- Service column -->
          <div class="flex items-center gap-2">
            <img
              :src="service.icon"
              :alt="service.name"
              class="w-6 h-6"
            />
            <span class="text-sm font-medium">{{ service.name }}</span>
          </div>

          <!-- Message column -->
          <div class="text-sm opacity-80 ">
            {{ service.message }}
          </div>
        </div>
      </div>
    </ScrollArea>
  </div>
</template>
