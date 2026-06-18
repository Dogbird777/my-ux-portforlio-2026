<script setup>
import { ref } from 'vue';

const experiences = [
  { 
    year: '2025', 
    role: 'Front-End Developer (B2B)', 
    company: 'FAW-VW',
    rationale: 'Engineered robust front-end architectures for enterprise-level B2B platforms, focusing on scalable UI components and streamlined data visualization.'
  },
  { 
    year: '2023', 
    role: 'Master of Interaction Design & Electronic Arts', 
    company: 'University of Sydney',
    rationale: 'Specialized in advanced prototyping, bridging user psychology with high-fidelity digital interfaces and interactive multimedia experiences.'
  },
  { 
    year: '2022', 
    role: 'Visual Communication Design Intern', 
    company: 'Trip.com',
    rationale: 'Assisted in the production of cross-platform visual assets, ensuring brand consistency across web and mobile touchpoints.'
  }
];

const hoveredIndex = ref(null);
</script>

<template>
  <section class="max-w-3xl">
    <Transition
      enter-active-class="transition-all duration-700 ease-out"
      enter-from-class="opacity-0 translate-y-8"
      enter-to-class="opacity-100 translate-y-0"
    >
      <div class="mb-24">
        <h2 class="text-sm font-bold uppercase tracking-[0.2em] text-[#0084D9] mb-12">
          Selected Experience
        </h2>
        
        <div 
          v-for="(job, index) in experiences" 
          :key="index"
          @mouseenter="hoveredIndex = index"
          @mouseleave="hoveredIndex = null"
          class="group relative py-8 border-b border-slate-200 flex items-start cursor-default rounded-xl px-4 transition-colors duration-500"
          :class="hoveredIndex === index ? 'bg-slate-50' : 'bg-transparent'"
        >
          <span class="w-24 text-slate-400 font-mono text-sm pt-1">
            {{ job.year }}
          </span>
          <div class="flex-1">
            <h3 class="text-2xl font-medium transition-all duration-300 text-slate-900 group-hover:text-[#0084D9]">
              {{ job.role }}
            </h3>
            <p class="text-slate-500 mt-1 font-medium">{{ job.company }}</p>
            
            <!-- Smooth Rationale Reveal -->
            <div 
              class="grid transition-all duration-500 ease-in-out"
              :class="hoveredIndex === index ? 'grid-rows-[1fr] opacity-100 mt-4' : 'grid-rows-[0fr] opacity-0 mt-0'"
            >
              <div class="overflow-hidden">
                <p class="text-slate-500 text-sm leading-relaxed max-w-2xl">
                  {{ job.rationale }}
                </p>
              </div>
            </div>

          </div>
        </div>
      </div>
    </Transition>

    <div class="mt-24">
      <h2 class="text-sm font-bold uppercase tracking-[0.2em] text-[#0084D9] mb-8">
        Expertise
      </h2>
      <div class="flex flex-wrap gap-4">
        <span 
          v-for="skill in ['UI/UX', 'Motion Design', 'Vue.js', 'Figma', '3D Asset Design']" 
          :key="skill"
          class="px-5 py-3 bg-white border border-slate-200 text-slate-700 text-sm rounded-full transition-all duration-300 hover:bg-[#0084D9]/10 hover:border-[#0084D9] hover:text-[#0084D9]"
        >
          {{ skill }}
        </span>
      </div>
    </div>
  </section>
</template>