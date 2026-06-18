<script setup>
import { ref } from 'vue'; // Added this line to fix the clipboard state
import loginCover from '../assets/covers/AudiUI_Thumbnail.png';
import audiCover from '../assets/covers/AudiUI_Thumbnail.png';
import networkCover from '../assets/covers/AudiUI_Thumbnail.png';
import aiVideoCover from '../assets/covers/AudiUI_Thumbnail.png';

const emailAddress = 'pmisnotafternoon777@gmail.com';
const copied = ref(false);

const copyEmail = async () => {
  try {
    await navigator.clipboard.writeText(emailAddress);
    copied.value = true;
    
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  } catch (err) {
    console.error('Failed to copy: ', err);
    window.location.href = `mailto:${emailAddress}`;
  }
};

const projects = [
  { 
    id: '01', 
    title: 'Enterprise Login 3D', 
    image: loginCover 
  },
  { 
    id: '02', 
    title: 'Audi Calendar Banner', 
    image: audiCover 
  },
  { 
    id: '03', 
    title: 'Isometric Data Network', 
    image: networkCover 
  },
  { 
    id: '04', 
    title: 'AI Character Animation', 
    image: aiVideoCover 
  }
];
</script>

<template>
  <section class="flex flex-col min-h-screen justify-between">
    <div>
      <Transition 
        enter-active-class="transition-all duration-1000 ease-out" 
        enter-from-class="opacity-0 translate-y-12" 
        enter-to-class="opacity-100 translate-y-0"
        appear
      >
        <div>
          <!-- Refined Title -->
          <h1 class="text-4xl md:text-[3.5rem] font-light tracking-wide text-slate-900 mb-8 leading-[1.2]">
            Pei Meng
            <span class="block text-2xl md:text-3xl text-transparent bg-clip-text bg-gradient-to-r from-[#0084D9] to-slate-400 italic font-['Playfair_Display'] font-normal mt-4 tracking-normal">
              Visual Designer and More
            </span>
          </h1>
          
          <!-- Refined Paragraph -->
          <p class="text-lg md:text-xl max-w-2xl text-slate-500 font-light leading-relaxed mb-20">
            Specializing in hi-fi UI/UX and digital storytelling. Focused on creating 
            minimalist interfaces that bridge aesthetics and function.
          </p>
        </div>
      </Transition>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-10 md:gap-16 mt-24">
        <div 
          v-for="project in projects" 
          :key="project.id"
          class="group aspect-[16/10] rounded-3xl overflow-hidden bg-slate-100 cursor-pointer transition-all duration-500 hover:-translate-y-2 hover:shadow-2xl hover:shadow-slate-200/60 relative"
        >
          <img 
            :src="project.image" 
            :alt="project.title"
            class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
          />
          
          <div class="absolute inset-0 flex flex-col justify-end p-8 z-10 pointer-events-none">
            <span class="text-xs font-bold uppercase tracking-widest text-white drop-shadow-md mb-1">
              Project {{ project.id }}
            </span>
            <span class="text-lg font-medium text-white drop-shadow-md opacity-0 translate-y-2 transition-all duration-500 group-hover:opacity-100 group-hover:translate-y-0">
              {{ project.title }}
            </span>
          </div>
          
          <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-black/0 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500 pointer-events-none"></div>
        </div>
      </div>
    </div>

    <footer class="mt-32 pt-12 border-t border-slate-100 flex flex-col md:flex-row justify-between items-start md:items-center gap-8 text-sm text-slate-400 font-light pb-12">
      <div class="max-w-md">
        <p class="leading-relaxed text-slate-500">
          Years of polishing, here are the paths. 
          <span class="block md:inline text-slate-400 italic font-['Playfair_Display'] mt-1 md:mt-0 md:ml-1">
            Imperfection is the way to another round of iteration.
          </span>
        </p>
      </div>
      
      <div class="flex flex-wrap gap-6 tracking-widest uppercase text-xs font-semibold text-slate-500">
        <button 
          @click="copyEmail" 
          class="transition-colors duration-300 uppercase tracking-widest text-xs font-semibold focus:outline-none min-w-[60px] text-left"
          :class="copied ? 'text-[#0084D9]' : 'hover:text-[#0084D9]'"
        >
          {{ copied ? 'Copied!' : 'Email' }}
        </button>
        <a 
          href="https://www.linkedin.com/in/peimeng-gong-257460285/" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="hover:text-[#0084D9] transition-colors duration-300"
        >
          LinkedIn
        </a>
        <a 
          href="https://www.youtube.com/@dogbirdkisskiss777/videos" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="hover:text-[#0084D9] transition-colors duration-300"
        >
          YouTube
        </a>
      </div>
    </footer>
  </section>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;1,400&display=swap');

.group {
  will-change: transform;
  position: relative; 
}
</style>