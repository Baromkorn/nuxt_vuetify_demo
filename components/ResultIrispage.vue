<template>
    <v-container class="fill-height">
        <v-responsive class="align-centerfill-height mx-auto" max-width="900">
            <!--v-img class="mb-4" height="150" src="~/assets/logo.png" /-->
            <div class="text-center">
                
                <v-btn prepend-icon="mdi-plus" class = "bg-blue" @click="$router.push('/resultI')">NEW VACCINE RECIPIENT</v-btn>   
                <div class="text-body-2 font-weight-light mb-n1">Vaccine recipient not found in the system</div>
                <!-- <h1 class="text-h2 font-weight-bold">Iris Page</h1> -->    
            </div>
        </v-responsive> 
    </v-container>
</template>