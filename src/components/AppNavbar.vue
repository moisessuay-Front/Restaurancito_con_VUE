<template>
    <nav class="navbar navbar-expand-lg bg-barraedit">
        <div class="container">
            <a class="navbar-brand col-2" href="#"><img class="logo-chefcito" :src="chefcito" alt="chefcito"></a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavAltMarkup" aria-controls="navbarNavAltMarkup" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
        <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
            <div class="navbar-nav ms-auto">
                <a class="nav-link text-white active fs-3" aria-current="page" href="#">{{ home }}</a>
                <a class="nav-link text-white fs-3" href="#">Nuestros Platos</a>
                <a class="nav-link text-white fs-3" href="#">Contactos</a>
            </div>
        </div>
    </div>
</nav>

</template>

<script setup>
    import chefcito from "@/assets/img/chefcito2.0.png"
    import {ref} from "vue";

    const home = ref("Inicio")

</script>

<style scoped>

.logo-chefcito {
    width: 30%;
}

</style>