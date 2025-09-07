<template>
  <main class="w-screen h-screen flex items-center justify-center bg-black relative">
    <div class="bg-white border-4 border-black w-[50vw] h-[40vh] flex flex-col justify-center items-center gap-6 shadow-[8px_8px_0px_rgba(0,0,0,1)] rounded-none">
      <h1 class="text-5xl font-extrabold text-black uppercase tracking-wide">
        Counter
      </h1>
      <span class="absolute bottom-0 text-white"><p>Misteri 30</p></span>
        <counter :label="angka.toString()" @increment="NumberIncrement" id="count"/> <!--nama increment harus sama sama yanf di countrer emit-->
    </div>
  </main>
</template>

<script setup>
  import { ref } from 'vue';
  import counter from './components/counter.vue';
  let angka = ref(0)


  function NumberIncrement(){
    if(angka.value >= 30){
         window.location.href = "https://youtu.be/00SzEcvCsTw?si=1yEPIKIyTJ72TFkg";
    } else{
         angka.value++
    }
}
</script>
