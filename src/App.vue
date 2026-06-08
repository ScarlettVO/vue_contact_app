<template>
    <Header title="Contact App" />
    <h1 class="text-danger">Contact App</h1>
    <router-view></router-view>
</template>


<script>
import Header from './components/Header.vue';
export default {
    components: {
        Header
    }
}
</script>

