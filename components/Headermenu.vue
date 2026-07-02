<template>
    <v-container>
        <v-btn class="bg-light-blue" style="margin-right: 10px;" @click="$router.push('/')">Go to Home</v-btn>
        <v-btn class="bg-cyan-darken-1" style="margin-right: 10px;" @click="$router.push('/detail')">Go to Detail</v-btn>
        <v-btn class="bg-teal" @click="$router.push('/about')">Go to About</v-btn>
        <v-btn class="bg-red" style="margin-left: 10px;"@click="$router.push('/scanI')">Go to Scan Irises</v-btn>
    </v-container>
</template>