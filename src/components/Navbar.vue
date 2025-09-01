<template>
    <header class="header">
        <nav class="navbar">
            <h1 class="logo">MyProfile</h1>
            <ul class="nav-links">
                <li><a href="/" class="home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#" @click.prevent="$emit('open-contact')">Contact</a></li>
            </ul>
        </nav>
    </header>
</template>

<script setup>
// No JS needed for static navbar
</script>
<style scoped>
ul {
    list-style: none;
    display: flex;
    gap: 1.5rem;
    margin: 0;
    padding: 0;
    
}
ul li a {
    text-decoration: none;
    font-weight: bold;
    transition: color 0.3s;
}
ul li a:hover {
    color: #3b82f6;
}

</style>
