<template>
    <main>
        <div class="container mb-5">
            <ToggleButton texto="Ver Seccion" @toggle = "mostrar = !mostrar"/>
            <ToggleSection
                v-if = "mostrar" 
            />
        </div>
        <section class="container mb-5">
            <h2 class="text-center text-black my-5 display-5 fw-normal">{{ subtitulo }}</h2>
            <div class="row gap-5 justify-content-evenly">
                <!-- Aqui deberian ir las tarjetas -->
                <div class="col-10 col-sm-10 col-md-5 col-lg-3"
                v-for = "card in cards"
                    :key="card.id"
                >
                    <Card 
                        :imagen="card.imagen"
                        :titulo="card.titulo"
                        :descripcion="card.descripcion"
                    />
                </div>
            </div>
        </section>
        <Payment/>
    </main>


</template>


<script setup>

import { ref } from 'vue'
import Payment from './Payment.vue'
import Card from './Card.vue'
const subtitulo = ref ("Nuestros Platos")

//importar imagenes
import papasfritas from '@/assets/img/papasfritas1.0.webp'
import ToggleButton from './ToggleButton.vue'
import ToggleSection from './ToggleSection.vue'


const cards = ref([
    {
        id: 1,
        titulo: "Bebidas",
        descripcion: "Tomate una bebida para el calor",
        imagen: papasfritas
    },
        {
        id: 2,
        titulo: "colaciones",
        descripcion: "almuerza con nosotros",
        imagen: papasfritas
    },
        {
        id: 3,
        titulo: "desayunos",
        descripcion: "comienza el dia con nuestro desayuno",
        imagen: papasfritas
    },
        {
        id: 4,
        titulo: "dulces",
        descripcion: "mejores dulces de la zona",
        imagen: papasfritas
    },
        {
        id: 5,
        titulo: "Empanadas",
        descripcion: "las empanadas más premiadas de la región",
        imagen: papasfritas
    },
        {
        id: 6,
        titulo: "Verduras",
        descripcion: "A nadie le gustan las verduras",
        imagen: papasfritas
    }
])

const mostrar = ref(false)

</script>



<style scoped>



</style>