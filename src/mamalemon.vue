<script setup>
  const mamalemon = "kue"
  const dirHTML= "<i>ee ayam</i>"
  const guru = "guru1"

  const dataguru = {
    status: "Pimpinan",
    angkatan: 5,
    nama: "ibrahim"
  }

  const kelas = {
    class: "guru1",
    id: "guru"
  }

  let buttone = false
  let angka = 0
  if(angka >= 10){
    buttone = true
  } 
  function Nambah(){
    angka++
  }

  function mae(){
    return "gue dari mae"
  }
</script>

<template>
  <h1>You did it!</h1>
  <p>
    {{ mamalemon }}
  </p>
  <p v-html="dirHTML"></p> <!-- ngambil var daeriatas-->
  <p v-bind:class="kelas.class">ibrahim movic</p> <!-- ngamvil nama class dari variable di atas pake v-bind-->
  <p :class="guru">muhammad salah{{ mamalemon }}</p> <!-- sama cumanversi shortcut-->
  <p :class="guru">{{ mae() }}</p> 
  <button :disabled="buttone" onclick="Nambah()">{{ angka }}</button>
  <ul v-bind="kelas"> <!--secara tidak langsung langsung input id sama class sesuai dengan yang di atas-->
    <h3>{{ dataguru.nama }}</h3>
    <li>{{ dataguru.status }}</li>
    <li>{{ dataguru.angkatan }}</li>
  </ul>

  <p>{{ angka + 2 * 1000  }}</p> <!-- bisa pake js expression choyyyyy-->
</template>

<style scoped>
  .guru1{
    background-color: red;
  }
</style>
