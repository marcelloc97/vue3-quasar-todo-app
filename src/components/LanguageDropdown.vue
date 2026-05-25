<template>
  <q-btn-dropdown auto-close stretch flat rounded icon="language">
    <q-list>
      <q-item clickable @click="$i18n.locale = 'pt-BR'">
        <q-item-section>
          <q-item-label> Português </q-item-label>
        </q-item-section>
      </q-item>
      <q-item clickable @click="$i18n.locale = 'en-US'">
        <q-item-section>
          <q-item-label> English </q-item-label>
        </q-item-section>
      </q-item>

      <q-separator />

      <q-item clickable @click="console.log('Ajude a traduzir')">
        <q-item-section avatar>
          <q-icon name="translate" color="primary" />
        </q-item-section>
        <q-item-section>
          <q-item-label class="text-primary">{{ $t('help_translate') }}</q-item-label>
        </q-item-section>
      </q-item>
    </q-list>
  </q-btn-dropdown>
</template>
