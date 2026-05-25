<script setup lang="ts">
import { ref } from 'vue';

const modelValue = defineModel({ default: false });

const email = ref('');

function openRegisterDialog(e: Event) {
  e.preventDefault();
  console.log('Opening Register dialog...');
}

function startSync() {
  console.log('Starting account sync...');
}
</script>

<template>
  <q-dialog
    backdrop-filter="blur(4px) grayscale(100%)"
    :model-value="modelValue"
    @update:model-value="(value) => (modelValue = value)"
  >
    <q-card class="q-pa-none q-ma-none">
      <q-card-section class="q-py-none q-mt-sm">
        <div class="row items-center justify-between text-h6">
          {{ $t('account.access_account') }}

          <q-btn round flat color="primary" icon="close" text-color="grey" v-close-popup />
        </div>

        <span class="text-grey text-caption">
          {{ $t('account.description') }}
        </span>
      </q-card-section>

      <q-card-section class="column q-mt-sm">
        <span>E-mail</span>
        <q-input
          v-model="email"
          outlined
          dense
          type="email"
          :placeholder="$t('your_mail').replace('_', '@')"
          class="q-mt-sm q-mb-md"
        />

        <q-btn
          color="primary"
          icon="login"
          class="q-mb-md q-pa-sm"
          :label="$t('start_sync')"
          @click="startSync"
        />

        <div class="text-grey text-caption">
          <span>{{ $t('account.advise_left') }}</span>
          <a href="#" class="text-blue" @click="openRegisterDialog">
            {{ $t('common.here').toLowerCase() }}
          </a>
          <span>{{ $t('account.advise_right') }}</span>
        </div>
      </q-card-section>
    </q-card>
  </q-dialog>
</template>
