<script setup lang="ts">
import { ref } from 'vue';

import LanguageDropdown from 'src/components/LanguageDropdown.vue';
import AccountSyncDialog from 'src/components/AccountSyncDialog.vue';

const userDialog = ref(false);
</script>

<template>
  <q-layout view="hhh lpR fFf">
    <q-header reveal elevated class="bg-primary text-white" height-hint="98">
      <q-toolbar>
        <q-toolbar-title>
          <q-avatar>
            <img src="https://cdn.quasar.dev/logo-v2/svg/logo-mono-white.svg" />
          </q-avatar>
          Title
        </q-toolbar-title>

        <q-tabs align="right">
          <q-btn stretch flat icon="person" round @click="userDialog = true" />

          <LanguageDropdown />
        </q-tabs>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />

      <!-- Account Sync Dialog -->
      <AccountSyncDialog v-model="userDialog" />
    </q-page-container>
  </q-layout>
</template>
