<script setup></script>

<template>
  <v-card elevation="3" max-width="1200" class="mx-auto">
    <v-layout>
      <v-app-bar color="blue-darken-1" dark>
        <template v-slot:prepend>
          <v-btn :to="{ name: 'home' }" text>Bienes Raices - VueFire</v-btn>
        </template>
        <template v-slot:append>
          <v-btn :to="{ name: 'home' }" text>Inicio</v-btn>
          <v-btn :to="{ name: 'login' }" text>Iniciar Sesión</v-btn>
        </template>
      </v-app-bar>
      <v-main>
        <v-container>
          <RouterView />
        </v-container>
      </v-main>
    </v-layout>
  </v-card>
</template>
