<script setup lang="ts">
import ListServicesContainer from './components/containers/listServicesContainer.vue';
import SmsVerificationContainer from './components/containers/smsVerificationContainer.vue';

</script>

<template>
  <div class="flex flex-col md:flex-row gap-4">
    <ListServicesContainer class=" w-full md:w-[35%] lg:w-[25%] xl:w-[22%]  h-fit md:h-screen p-4" />
    <SmsVerificationContainer class="w-full  md:w-[65%]  lg:w-[75%] xl:w-[78%] py-4" />
  </div>
</template>
