<script setup>
import { ref, reactive, onMounted, onUnmounted, computed, nextTick, watch } from 'vue'
import {
  Bars3Icon,
  XMarkIcon,
  ArrowRightIcon,
  ArrowUpIcon,
  ArrowUpRightIcon,
  CheckCircleIcon,
  ShieldCheckIcon,
  WrenchScrewdriverIcon,
  MapPinIcon,
  PhoneIcon,
  ClockIcon,
  CpuChipIcon,
  DocumentTextIcon,
  PlusIcon,
  MinusIcon,
  ChatBubbleLeftRightIcon,
  SunIcon,
  MoonIcon
} from '@heroicons/vue/24/outline'
import { StarIcon } from '@heroicons/vue/24/solid'
import TechBackground from './components/TechBackground.vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

// ========================================================
// CONFIGURACIÓN DE CONTACTO TALLER LUTECIA
// ========================================================
const WHATSAPP_NUMBER = '525563490611'
const TELEFONO_TEL = '5563490611'
const TELEFONO_DISPLAY = '(55) 6349-0611'
const DIRECCION_COMPLETA = 'Av. Carlos Hank González Mz. 176 Lt. 15, Fracc. Río de Luz, Ecatepec de Morelos, C.P. 55100, Estado de México.'

const buildWhatsappUrl = (mensaje) => {
  return `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(mensaje)}`
}

// ========================================================
// TEMA CLARO / OSCURO (AZUL MARINO LUTECIA)
// ========================================================
const THEME_KEY = 'lutecia-theme'
const isDark = ref(true)

const applyTheme = (dark) => {
  document.documentElement.classList.toggle('dark', dark)
  const themeColorMeta = document.querySelector('meta[name="theme-color"]')
  if (themeColorMeta) {
    themeColorMeta.setAttribute('content', dark ? '#071124' : '#F4F2EC')
  }
}

const toggleTheme = () => {
  isDark.value = !isDark.value
  applyTheme(isDark.value)
  try {
    localStorage.setItem(THEME_KEY, isDark.value ? 'dark' : 'light')
  } catch {
    // Ignorar si storage no está disponible
  }
}

const mobileMenuOpen = ref(false)
const categoriaFiltro = ref('todos')
const showBackToTop = ref(false)
const isScrolled = ref(false)
const faqAbierta = ref(0)

const toggleFaq = (idx) => {
  faqAbierta.value = faqAbierta.value === idx ? -1 : idx
}

const handleScroll = () => {
  showBackToTop.value = window.scrollY > 400
  isScrolled.value = window.scrollY > 24
}

const handleKeydown = (e) => {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

watch(mobileMenuOpen, (open) => {
  document.body.style.overflow = open ? 'hidden' : ''
})

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

let gsapCtx = null

// Formulario rápido de cotización directa a WhatsApp
const cotizacion = reactive({
  nombre: '',
  modelo: '',
  servicio: 'Afinación Mayor y Menor',
  mensaje: ''
})

const opcionesServicios = [
  'Afinación Mayor y Menor',
  'Sistema de Frenos y Módulo ABS',
  'Kit de Distribución y Bandas',
  'Suspensión, Amortiguadores y Dirección',
  'Embrague / Clutch y Transmisiones',
  'Diagnóstico por Escáner / Testigo Check Engine',
  'Sistema Eléctrico y Aire Acondicionado',
  'Reparación General / Otro'
]

const enviarCotizacionWhatsapp = () => {
  const nombre = cotizacion.nombre.trim() || 'Cliente'
  const modelo = cotizacion.modelo.trim() || 'Vehículo Renault'
  const detalle = cotizacion.mensaje.trim() || 'Solicito información y cotización del servicio.'

  const texto = [
    'Hola Taller Lutecia, me gustaría cotizar un servicio para mi auto:',
    `- Nombre: ${nombre}`,
    `- Modelo: ${modelo}`,
    `- Servicio: ${cotizacion.servicio}`,
    `- Detalle: ${detalle}`
  ].join('\n')

  window.open(buildWhatsappUrl(texto), '_blank', 'noopener,noreferrer')
}

// Métricas de trayectoria
const metricas = [
  { codigo: '01', valor: '+15', sufijo: 'Años', etiqueta: 'De Experiencia', detalle: 'Especialistas exclusivos en Renault' },
  { codigo: '02', valor: '+6,500', sufijo: '', etiqueta: 'Autos Atendidos', detalle: 'Clientes satisfechos en EdoMex y CDMX' },
  { codigo: '03', valor: '100%', sufijo: '', etiqueta: 'Garantía Escrita', detalle: 'En refacciones y mano de obra' },
  { codigo: '04', valor: '17+', sufijo: 'Modelos', etiqueta: 'Gama Renault', detalle: 'Desde 2001 hasta línea 2026' }
]

// Puntos de inspección del dossier hero
const puntosInspeccion = [
  {
    codigo: 'CHK-01',
    titulo: 'Escaneo de Motor',
    descripcion: 'Detección de códigos de falla y borrado de testigos en tablero.'
  },
  {
    codigo: 'CHK-02',
    titulo: 'Fluidos y Filtros',
    descripcion: 'Uso estricto de especificaciones recomendadas por el fabricante.'
  },
  {
    codigo: 'CHK-03',
    titulo: 'Hoja Digital Oficial',
    descripcion: 'Nota con desglose de mano de obra y garantía documentada.'
  }
]

// Qué es lo que hacemos
const pilares = [
  {
    numero: '01',
    titulo: 'Diagnóstico Computarizado Especializado',
    descripcion: 'Utilizamos escáneres con protocolos de comunicación específicos para Renault, detectando fallas en módulos ECU, sistemas de inyección, ABS y bolsas de aire sin adivinanzas.',
    icono: CpuChipIcon
  },
  {
    numero: '02',
    titulo: 'Mantenimiento Preventivo y Correctivo',
    descripcion: 'Aplicamos los programas oficiales de servicio según kilometraje, utilizando lubricantes sintéticos aprobados (Elf/Motrio) y refacciones de alta durabilidad.',
    icono: WrenchScrewdriverIcon
  },
  {
    numero: '03',
    titulo: 'Inspección Transparente con Nota Digital',
    descripcion: 'Revisamos minuciosamente cada vehículo a su llegada y emitimos una nota de servicio profesional con diagrama de carrocería, desglose de costos y garantía clara.',
    icono: DocumentTextIcon
  }
]

// Lista detallada de servicios
const servicios = [
  {
    numero: '01',
    nombre: 'Afinación Mayor y Menor',
    descripcion: 'Cambio de aceite sintético de viscosidad homologada, reemplazo de bujías, filtro de aire, filtro de aceite, filtro de gasolina y lavado de cuerpo de aceleración.',
    badge: 'Más Solicitado',
    destacado: true
  },
  {
    numero: '02',
    nombre: 'Sistema de Frenos y Seguridad',
    descripcion: 'Cambio de balatas de compuesto cerámico, rectificado de discos y tambores, purga hidráulica con líquido DOT 4 y revisión del módulo ABS.',
    badge: 'Seguridad',
    destacado: false
  },
  {
    numero: '03',
    nombre: 'Kit de Distribución y Bandas',
    descripcion: 'Reemplazo preventivo del kit de distribución (banda, poleas tensoras y bomba de agua) para evitar daños severos al motor por desgaste de tiempo.',
    badge: 'Crítico',
    destacado: true
  },
  {
    numero: '04',
    nombre: 'Suspensión y Dirección',
    descripcion: 'Diagnóstico y sustitución de amortiguadores, bases, horquillas, terminales, bieletas, bujes y alineación de precisión para un manejo suave y seguro.',
    badge: 'Confort',
    destacado: false
  },
  {
    numero: '05',
    nombre: 'Embrague y Transmisiones',
    descripcion: 'Mantenimiento y cambio de kit de clutch (disco, prensa y collarín), revisión de transmisiones manuales, automáticas y cajas CVT con fluidos especializados.',
    badge: 'Rendimiento',
    destacado: false
  },
  {
    numero: '06',
    nombre: 'Sistema Eléctrico y Climatización',
    descripcion: 'Reparación de marchas, alternadores, diagnóstico de sensores, recarga y detección de fugas de gas refrigerante en aire acondicionado.',
    badge: 'Electrónica',
    destacado: false
  }
]

// Catálogo Renault atendido
const catalogoVehiculos = [
  { nombre: 'DUSTER', categoria: 'suv', descripcion: '1.6L, 2.0L y Turbo 1.3L', icono: 'SUV', años: '2012 — 2026', servicios: 'Distribución • 4x4 • Frenos' },
  { nombre: 'KWID', categoria: 'hatchback', descripcion: '1.0L 3 Cilindros SCe', icono: 'Compacto', años: '2019 — 2026', servicios: 'Afinación • Suspensión • Frenos' },
  { nombre: 'KWID E-TECH', categoria: 'electrico', descripcion: '100% Eléctrico 65 HP', icono: 'EV', años: '2023 — 2026', servicios: 'Diagnóstico EV • Batería • Frenada' },
  { nombre: 'STEPWAY', categoria: 'crossover', descripcion: '1.6L K4M / HR16', icono: 'Crossover', años: '2010 — 2025', servicios: 'Banda de Tiempo • Suspensión • Frenos' },
  { nombre: 'SANDERO', categoria: 'hatchback', descripcion: '1.6L 8V, 16V / R.S. 2.0L', icono: 'Hatchback', años: '2010 — 2021', servicios: 'Afinación • Embrague • Frenos' },
  { nombre: 'LOGAN', categoria: 'sedan', descripcion: '1.6L K4M / HR16 Familiar', icono: 'Sedán', años: '2014 — 2025', servicios: 'Distribución • Afinación • Frenos' },
  { nombre: 'OROCH', categoria: 'trabajo', descripcion: '1.6L, 2.0L y Turbo 1.3L', icono: 'Pickup', años: '2018 — 2026', servicios: 'Embrague • Suspensión Carga • Frenos' },
  { nombre: 'KOLEOS', categoria: 'suv', descripcion: '2.5L CVT / 2.0L Turbo', icono: 'SUV Luxe', años: '2008 — 2026', servicios: 'Caja CVT • Escaneo • Frenos' },
  { nombre: 'KANGOO', categoria: 'trabajo', descripcion: '1.6L Carga y Pasajeros', icono: 'Utilitario', años: '2004 — 2026', servicios: 'Distribución • Afinación • Suspensión' },
  { nombre: 'KANGOO E-TECH', categoria: 'electrico', descripcion: 'Eléctrico Utilitario Pro', icono: 'EV Trabajo', años: 'Por confirmar', servicios: 'Escaneo Can Clip • Mantenimiento' },
  { nombre: 'KARDIAN', categoria: 'suv', descripcion: '1.0L Turbo TCe 3 Cil.', icono: 'Nuevo SUV', años: '2024 — 2026', servicios: 'Turbo TCe • Inyección • Calibración' },
  { nombre: 'ARKANA', categoria: 'electrico', descripcion: 'Micro-Híbrido Turbo 1.3L', icono: 'Híbrido', años: '2024 — 2026', servicios: 'Sistema Híbrido • Batería • Frenos' },
  { nombre: 'CLIO', categoria: 'hatchback', descripcion: '1.6L K4M y 2.0L Sport', icono: 'Clásico', años: '2001 — 2017', servicios: 'Kit Distribución • Frenos • Afinación' },
  { nombre: 'MEGANE', categoria: 'sedan', descripcion: 'I, II, Hatchback y Sedán', icono: 'Clásico', años: '2000 — 2010', servicios: 'Sistema Eléctrico • Banda • Frenos' },
  { nombre: 'FLUENCE', categoria: 'sedan', descripcion: '2.0L M4R / Caja CVT', icono: 'Sedán', años: '2010 — 2017', servicios: 'Transmisión CVT • Motor M4R • Frenos' },
  { nombre: 'SCENIC', categoria: 'crossover', descripcion: '1.6L / 2.0L Familiar', icono: 'Monovolumen', años: '2001 — 2009', servicios: 'Distribución • Confort • Frenos' },
  { nombre: 'PLATINA', categoria: 'sedan', descripcion: '1.6L K4M 16 Válvulas', icono: 'Económico', años: '2002 — 2010', servicios: 'Kit Distribución • Afinación • Frenos' }
]

const categorias = [
  { id: 'todos', nombre: 'Todos los Modelos' },
  { id: 'suv', nombre: 'SUVs y Crossovers' },
  { id: 'hatchback', nombre: 'Hatchbacks y Sedanes' },
  { id: 'trabajo', nombre: 'Utilitarios y Trabajo' },
  { id: 'electrico', nombre: 'Híbridos y Eléctricos' }
]

const contarCategoria = (catId) => {
  if (catId === 'todos') return catalogoVehiculos.length
  if (catId === 'hatchback') {
    return catalogoVehiculos.filter(v => v.categoria === 'hatchback' || v.categoria === 'sedan').length
  }
  if (catId === 'suv') {
    return catalogoVehiculos.filter(v => v.categoria === 'suv' || v.categoria === 'crossover').length
  }
  return catalogoVehiculos.filter(v => v.categoria === catId).length
}

const vehiculosFiltrados = computed(() => {
  if (categoriaFiltro.value === 'todos') return catalogoVehiculos
  if (categoriaFiltro.value === 'hatchback') {
    return catalogoVehiculos.filter(v => v.categoria === 'hatchback' || v.categoria === 'sedan')
  }
  if (categoriaFiltro.value === 'suv') {
    return catalogoVehiculos.filter(v => v.categoria === 'suv' || v.categoria === 'crossover')
  }
  return catalogoVehiculos.filter(v => v.categoria === categoriaFiltro.value)
})

const preguntasFrecuentes = [
  {
    pregunta: '¿Qué modelos de autos Renault reparan en Taller Lutecia?',
    respuesta: 'Atendemos toda la gama Renault en México desde modelos 2001 hasta 2026: Duster, Kwid, Kwid E-Tech, Stepway, Sandero, Logan, Oroch, Koleos, Kangoo, Kardian, Arkana, Clio, Megane, Fluence, Scenic y Platina.'
  },
  {
    pregunta: '¿Los trabajos de reparación y afinación incluyen garantía?',
    respuesta: 'Sí. Entregamos una nota de servicio oficial con el desglose completo de refacciones, mano de obra y garantía por escrito, además de una inspección visual de 25 puntos de seguridad.'
  },
  {
    pregunta: '¿Cada cuántos kilómetros se recomienda hacer la afinación y el cambio de banda de tiempo?',
    respuesta: 'La afinación y cambio de aceite sintético se recomienda cada 10,000 kilómetros o 6 meses. El kit de distribución (banda de tiempo, poleas y bomba de agua) debe reemplazarse preventivamente cada 60,000 kilómetros o 4 años para evitar daños graves en el motor.'
  },
  {
    pregunta: '¿Hacen diagnóstico por escáner si mi carro prendió el testigo Check Engine?',
    respuesta: 'Sí. Contamos con escáner computarizado especializado para protocolos Renault que lee códigos de falla reales en motor, transmisión automática, frenos ABS, sensores de oxígeno y bolsas de aire.'
  },
  {
    pregunta: '¿Dónde está ubicado Taller Lutecia y cuál es el horario de atención?',
    respuesta: 'Estamos en Av. Carlos Hank González Mz. 176 Lt. 15, Fracc. Río de Luz, C.P. 55100, Ecatepec de Morelos, Estado de México. Atendemos de lunes a viernes de 8:00 AM a 6:00 PM y sábados de 8:00 AM a 2:00 PM.'
  }
]

onMounted(async () => {
  try {
    const saved = localStorage.getItem(THEME_KEY)
    isDark.value = saved !== 'light'
  } catch {
    isDark.value = true
  }
  applyTheme(isDark.value)

  await nextTick()

  gsapCtx = gsap.context(() => {
    const heroTl = gsap.timeline({ defaults: { ease: 'power3.out' } })
    heroTl
      .from('.gsap-hero-kicker', { opacity: 0, y: 14, duration: 0.55 })
      .from('.gsap-hero-title', { opacity: 0, y: 24, duration: 0.7 }, '-=0.35')
      .from('.gsap-hero-desc', { opacity: 0, y: 18, duration: 0.6 }, '-=0.4')
      .from('.gsap-hero-actions', { opacity: 0, y: 16, duration: 0.55 }, '-=0.35')
      .from('.gsap-hero-dossier', { opacity: 0, y: 28, duration: 0.75 }, '-=0.45')

    const animarSeccion = (targets, trigger) => {
      gsap.fromTo(
        targets,
        { opacity: 0, y: 24 },
        {
          opacity: 1,
          y: 0,
          duration: 0.6,
          stagger: 0.08,
          ease: 'power2.out',
          scrollTrigger: {
            trigger,
            start: 'top 90%',
            toggleActions: 'play none none none',
            once: true
          },
          clearProps: 'opacity,transform'
        }
      )
    }

    animarSeccion('.gsap-metrica-item', '.gsap-metricas-band')
    animarSeccion('.gsap-pilar-item', '.gsap-pilares-section')
    animarSeccion('.gsap-servicio-item', '.gsap-servicios-section')
    animarSeccion('.gsap-faq-item', '.gsap-faq-section')
    animarSeccion('.gsap-contacto-item', '.gsap-contacto-section')
  })

  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('keydown', handleKeydown)
  handleScroll()

  setTimeout(() => {
    ScrollTrigger.refresh()
  }, 200)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
  if (gsapCtx) {
    gsapCtx.revert()
  }
})
</script>

<template>
  <div class="min-h-screen relative isolate text-[#111215] dark:text-[#F1F5FB] selection:bg-[#1145B5] dark:selection:bg-[#F2B705] selection:text-white dark:selection:text-[#071124] w-full max-w-full overflow-x-clip transition-colors duration-200">
    <!-- Fondo arquitectónico de papel técnico / azul marino blueprint -->
    <TechBackground />

    <!-- ======================================================== -->
    <!-- BARRA SUPERIOR DE INFORMACIÓN DE TALLER                  -->
    <!-- ======================================================== -->
    <div class="hidden sm:block bg-[#111215] dark:bg-[#040B18] text-[#E6E3DA] border-b border-white/10 dark:border-[#1E3A6E]">
      <div class="w-full px-4 sm:px-6 lg:px-10 xl:px-12 h-9 flex items-center justify-between text-[11px] font-mono-tech tracking-wide">
        <div class="flex items-center gap-3 min-w-0 truncate">
          <span class="inline-flex items-center gap-1.5 text-[#F2B705] font-semibold shrink-0">
            <span class="size-1.5 rounded-full bg-[#F2B705]"></span>
            ECATEPEC · RÍO DE LUZ
          </span>
          <span class="text-white/25">|</span>
          <span class="truncate text-white/75 dark:text-[#B6C4DC]">Av. Carlos Hank González Mz. 176 Lt. 15</span>
        </div>

        <div class="flex items-center gap-4 shrink-0">
          <span class="hidden lg:inline text-white/65 dark:text-[#7D93B8]">LUN–VIE 8:00–18:00 · SÁB 8:00–14:00</span>
          <a
            :href="`tel:${TELEFONO_TEL}`"
            class="inline-flex items-center gap-1.5 text-white hover:text-[#F2B705] transition-colors font-semibold"
          >
            <PhoneIcon class="size-3.5 text-[#F2B705]" />
            <span>{{ TELEFONO_DISPLAY }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- ======================================================== -->
    <!-- HEADER EDITORIAL ARCHITECTURAL                           -->
    <!-- ======================================================== -->
    <header
      :class="[
        'sticky top-0 z-50 transition-all duration-200 border-b pt-[env(safe-area-inset-top)]',
        isScrolled
          ? 'bg-[#F4F2EC]/95 dark:bg-[#071124]/95 backdrop-blur-md border-[#111215]/15 dark:border-[#1E3A6E] shadow-[0_6px_24px_rgba(17,18,21,0.06)] dark:shadow-[0_10px_30px_rgba(3,8,18,0.65)]'
          : 'bg-[#F4F2EC]/80 dark:bg-[#071124]/85 backdrop-blur-sm border-[#D8D3C8] dark:border-[#1E3A6E]/80'
      ]"
    >
      <div class="w-full px-4 sm:px-6 lg:px-10 xl:px-12 h-[4.5rem] sm:h-20 flex items-center justify-between gap-2.5 sm:gap-4 lg:gap-6">
        <!-- Botón Hamburguesa a la izquierda en móvil -->
        <div class="flex md:hidden items-center shrink-0">
          <button
            type="button"
            class="size-10 bg-[#111215] dark:bg-[#1E5AF0] text-white flex items-center justify-center active:scale-95 transition-transform cursor-pointer"
            @click="mobileMenuOpen = true"
            aria-label="Abrir menú"
            :aria-expanded="mobileMenuOpen"
          >
            <Bars3Icon class="size-5" />
          </button>
        </div>

        <!-- Marca (en móvil: nombre centrado y logo a la derecha; en desktop: logo a la izquierda) -->
        <a href="#" class="group flex items-center justify-end md:justify-start gap-2.5 sm:gap-3 min-w-0 flex-1 md:flex-initial md:shrink-0 focus:outline-none" aria-label="Inicio Servicio Renault Lutecia">
          <div class="relative size-10 sm:size-11 bg-[#111215] dark:bg-[#0D1B36] dark:border dark:border-[#3B82F6]/60 flex items-center justify-center shrink-0 transition-transform duration-200 group-hover:-translate-y-0.5 order-2 md:order-1">
            <div class="absolute inset-x-0 bottom-0 h-1 bg-[#F2B705]"></div>
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 66 86" class="size-5 sm:size-6 fill-white">
              <path d="m52.3 43-23 43H23L0 43 22.9 0h6.5L6.5 43l19.6 36.9L45.7 43 34.3 21.5l3.3-6.1L52.3 43zM42.5 0h-6.6L13.1 43l14.7 27.6 3.2-6.1L19.6 43 39.2 6l19.6 37-22.9 43h6.6l22.8-43L42.5 0z" />
            </svg>
          </div>
          <div class="flex flex-col items-center md:items-start text-center md:text-left flex-1 md:flex-initial min-w-0 order-1 md:order-2">
            <span class="font-display font-extrabold text-[15px] sm:text-lg tracking-tight text-[#111215] dark:text-white leading-none whitespace-nowrap">
              Servicio Renault <span class="text-[#1145B5] dark:text-[#60A5FA]">Lutecia</span>
            </span>
            <span class="font-mono-tech text-[9px] sm:text-[10px] uppercase tracking-[0.1em] sm:tracking-[0.14em] text-[#575962] dark:text-[#F2B705] mt-1 whitespace-nowrap">
              Taller Mecánico Especializado
            </span>
          </div>
        </a>

        <!-- Navegación Desktop -->
        <nav class="hidden lg:flex items-center gap-1 xl:gap-2" aria-label="Navegación principal">
          <a href="#que-hacemos" class="px-3 xl:px-4 py-2 text-sm font-medium whitespace-nowrap text-[#4D5059] dark:text-[#B6C4DC] hover:text-[#111215] dark:hover:text-[#F2B705] transition-colors">
            Qué Hacemos
          </a>
          <a href="#servicios" class="px-3 xl:px-4 py-2 text-sm font-medium whitespace-nowrap text-[#4D5059] dark:text-[#B6C4DC] hover:text-[#111215] dark:hover:text-[#F2B705] transition-colors">
            Servicios
          </a>
          <a href="#vehiculos" class="px-3 xl:px-4 py-2 text-sm font-medium whitespace-nowrap text-[#4D5059] dark:text-[#B6C4DC] hover:text-[#111215] dark:hover:text-[#F2B705] transition-colors">
            Modelos Renault
          </a>
          <a href="#preguntas-frecuentes" class="px-3 xl:px-4 py-2 text-sm font-medium whitespace-nowrap text-[#4D5059] dark:text-[#B6C4DC] hover:text-[#111215] dark:hover:text-[#F2B705] transition-colors">
            Preguntas
          </a>
          <a href="#contacto" class="px-3 xl:px-4 py-2 text-sm font-medium whitespace-nowrap text-[#4D5059] dark:text-[#B6C4DC] hover:text-[#111215] dark:hover:text-[#F2B705] transition-colors">
            Contacto
          </a>
        </nav>

        <!-- Acciones Desktop -->
        <div class="hidden md:flex items-center gap-2.5 shrink-0">
          <!-- Selector Modo Claro / Oscuro -->
          <button
            type="button"
            @click="toggleTheme"
            class="size-10 inline-flex items-center justify-center bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/20 dark:border-[#3B82F6]/60 text-[#111215] dark:text-[#F2B705] hover:border-[#111215] dark:hover:border-[#F2B705] transition-colors cursor-pointer"
            :aria-label="isDark ? 'Cambiar a modo claro' : 'Cambiar a modo oscuro'"
            :title="isDark ? 'Modo claro' : 'Modo oscuro'"
          >
            <SunIcon v-if="isDark" class="size-5" />
            <MoonIcon v-else class="size-5" />
          </button>

          <a
            :href="`tel:${TELEFONO_TEL}`"
            class="hidden xl:inline-flex items-center gap-2 px-3.5 py-2.5 text-xs font-mono-tech font-semibold text-[#111215] dark:text-white border border-[#111215]/20 dark:border-[#2B5094] hover:border-[#111215] dark:hover:border-[#F2B705] bg-[#FCFBF8] dark:bg-[#0D1B36] transition-colors"
          >
            <PhoneIcon class="size-3.5 text-[#1145B5] dark:text-[#F2B705]" />
            <span>{{ TELEFONO_DISPLAY }}</span>
          </a>

          <a
            :href="buildWhatsappUrl('Hola Taller Lutecia, me gustaría agendar una cita o cotizar un servicio para mi auto Renault.')"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-5 py-2.5 bg-[#1145B5] dark:bg-[#1E5AF0] hover:bg-[#0B3591] dark:hover:bg-[#3B74FF] text-white text-sm font-semibold transition-colors cursor-pointer"
          >
            <ChatBubbleLeftRightIcon class="size-4" />
            <span>Cotizar por WhatsApp</span>
          </a>
        </div>

        <!-- Controles Móviles removidos del header; viven dentro del menú hamburguesa -->
      </div>

      <!-- Drawer Móvil (abre desde la izquierda) -->
      <Teleport to="body">
        <transition
          enter-active-class="transition-opacity duration-200 ease-out"
          enter-from-class="opacity-0"
          enter-to-class="opacity-100"
          leave-active-class="transition-opacity duration-150 ease-in"
          leave-from-class="opacity-100"
          leave-to-class="opacity-0"
        >
          <div
            v-if="mobileMenuOpen"
            class="fixed inset-0 z-[60] bg-[#111215]/70 dark:bg-[#030812]/80 backdrop-blur-xs md:hidden"
            @click="mobileMenuOpen = false"
            aria-hidden="true"
          />
        </transition>

        <transition
          enter-active-class="transition-transform duration-200 ease-out"
          enter-from-class="-translate-x-full"
          enter-to-class="translate-x-0"
          leave-active-class="transition-transform duration-150 ease-in"
          leave-from-class="translate-x-0"
          leave-to-class="-translate-x-full"
        >
          <aside
            v-if="mobileMenuOpen"
            role="dialog"
            aria-modal="true"
            aria-label="Menú de navegación"
            class="fixed inset-y-0 left-0 z-[70] w-80 max-w-[85vw] bg-[#F4F2EC] dark:bg-[#071124] border-r-2 border-[#111215] dark:border-[#F2B705] px-6 pt-[calc(1.5rem+env(safe-area-inset-top))] pb-[calc(1.5rem+env(safe-area-inset-bottom))] flex flex-col justify-between md:hidden shadow-2xl"
          >
            <div>
              <div class="flex items-center justify-between pb-5 border-b border-[#D8D3C8] dark:border-[#1E3A6E]">
                <div>
                  <div class="font-display font-extrabold text-sm text-[#111215] dark:text-white">SERVICIO RENAULT LUTECIA</div>
                  <div class="font-mono-tech text-[10px] text-[#575962] dark:text-[#F2B705] mt-0.5">{{ TELEFONO_DISPLAY }}</div>
                </div>
                <button
                  type="button"
                  class="size-9 bg-[#111215] dark:bg-[#0D1B36] dark:border dark:border-[#3B82F6] text-white flex items-center justify-center cursor-pointer"
                  @click="mobileMenuOpen = false"
                  aria-label="Cerrar menú"
                >
                  <XMarkIcon class="size-5" />
                </button>
              </div>

              <nav class="mt-6 flex flex-col divide-y divide-[#D8D3C8] dark:divide-[#1E3A6E]">
                <a href="#que-hacemos" @click="mobileMenuOpen = false" class="py-3.5 font-display font-bold text-lg text-[#111215] dark:text-white hover:text-[#1145B5] dark:hover:text-[#F2B705] flex items-center justify-between">
                  <span>Qué Hacemos</span>
                  <span class="font-mono-tech text-xs text-[#767A85] dark:text-[#60A5FA]">01</span>
                </a>
                <a href="#servicios" @click="mobileMenuOpen = false" class="py-3.5 font-display font-bold text-lg text-[#111215] dark:text-white hover:text-[#1145B5] dark:hover:text-[#F2B705] flex items-center justify-between">
                  <span>Servicios</span>
                  <span class="font-mono-tech text-xs text-[#767A85] dark:text-[#60A5FA]">02</span>
                </a>
                <a href="#vehiculos" @click="mobileMenuOpen = false" class="py-3.5 font-display font-bold text-lg text-[#111215] dark:text-white hover:text-[#1145B5] dark:hover:text-[#F2B705] flex items-center justify-between">
                  <span>Carros que Recibimos</span>
                  <span class="font-mono-tech text-xs text-[#767A85] dark:text-[#60A5FA]">03</span>
                </a>
                <a href="#preguntas-frecuentes" @click="mobileMenuOpen = false" class="py-3.5 font-display font-bold text-lg text-[#111215] dark:text-white hover:text-[#1145B5] dark:hover:text-[#F2B705] flex items-center justify-between">
                  <span>Preguntas Frecuentes</span>
                  <span class="font-mono-tech text-xs text-[#767A85] dark:text-[#60A5FA]">04</span>
                </a>
                <a href="#contacto" @click="mobileMenuOpen = false" class="py-3.5 font-display font-bold text-lg text-[#111215] dark:text-white hover:text-[#1145B5] dark:hover:text-[#F2B705] flex items-center justify-between">
                  <span>Contacto</span>
                  <span class="font-mono-tech text-xs text-[#767A85] dark:text-[#60A5FA]">05</span>
                </a>
              </nav>
            </div>

            <div class="space-y-2.5 pt-5 border-t border-[#D8D3C8] dark:border-[#1E3A6E]">
              <button
                type="button"
                @click="toggleTheme"
                class="w-full py-2.5 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#D8D3C8] dark:border-[#2B5094] text-[#111215] dark:text-[#F2B705] font-mono-tech text-xs font-semibold uppercase tracking-wider flex items-center justify-center gap-2 cursor-pointer"
              >
                <SunIcon v-if="isDark" class="size-4" />
                <MoonIcon v-else class="size-4" />
                <span>{{ isDark ? 'Cambiar a Modo Claro' : 'Cambiar a Modo Oscuro' }}</span>
              </button>
              <a
                :href="`tel:${TELEFONO_TEL}`"
                @click="mobileMenuOpen = false"
                class="w-full py-3 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215] dark:border-[#3B82F6] text-[#111215] dark:text-white font-mono-tech font-bold text-sm flex items-center justify-center gap-2"
              >
                <PhoneIcon class="size-4 text-[#1145B5] dark:text-[#F2B705]" />
                <span>Llamar {{ TELEFONO_DISPLAY }}</span>
              </a>
              <a
                :href="buildWhatsappUrl('Hola Taller Lutecia, me gustaría agendar una cita o cotizar un servicio para mi auto Renault.')"
                target="_blank"
                rel="noopener noreferrer"
                @click="mobileMenuOpen = false"
                class="w-full py-3.5 bg-[#1145B5] dark:bg-[#1E5AF0] text-white font-semibold text-sm flex items-center justify-center gap-2"
              >
                <ChatBubbleLeftRightIcon class="size-4" />
                <span>Cotizar por WhatsApp</span>
              </a>
            </div>
          </aside>
        </transition>
      </Teleport>
    </header>

    <main>
      <!-- ======================================================== -->
      <!-- HERO EDITORIAL ASIMÉTRICO + DOSSIER DE RECEPCIÓN         -->
      <!-- ======================================================== -->
      <section class="relative pt-10 pb-16 sm:pt-16 sm:pb-24 lg:pt-20 lg:pb-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">
            <!-- Columna Editorial Principal (7 cols) -->
            <div class="lg:col-span-7">
              <div class="gsap-hero-kicker inline-flex items-center gap-2.5 px-3 py-1.5 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/15 dark:border-[#2B5094] mb-6">
                <span class="size-2 bg-[#F2B705]"></span>
                <span class="font-mono-tech text-[11px] sm:text-xs font-semibold uppercase tracking-[0.12em] text-[#111215] dark:text-[#F2B705]">
                  Taller Lutecia · +15 Años Exclusivos en Renault
                </span>
              </div>

              <h1 class="gsap-hero-title font-display font-extrabold text-[2.5rem] sm:text-6xl lg:text-[4.15rem] text-[#111215] dark:text-white leading-[0.99] tracking-[-0.03em]">
                <span class="text-[#1145B5] dark:text-[#4F8BFF]">Servicio Renault Lutecia</span> especializado para arreglar tu auto.
              </h1>

              <p class="gsap-hero-desc mt-6 text-base sm:text-lg text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed max-w-2xl">
                Taller mecánico especializado en <strong class="text-[#111215] dark:text-white font-semibold">Av. Carlos Hank González, Río de Luz, Ecatepec</strong>. Afinación mayor y menor, frenos, transmisiones automáticas y manuales, sistema eléctrico, suspensión, kit de distribución y escaneo de motor con <strong class="text-[#111215] dark:text-[#F2B705] font-semibold">garantía por escrito</strong>.
              </p>

              <!-- Acciones principales -->
              <div class="gsap-hero-actions mt-8 flex flex-col sm:flex-row sm:items-center gap-3.5">
                <a
                  :href="buildWhatsappUrl('Hola Taller Lutecia, quiero agendar un servicio o cotizar una reparación para mi auto Renault.')"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2.5 bg-[#1145B5] dark:bg-[#1E5AF0] hover:bg-[#0B3591] dark:hover:bg-[#3B74FF] text-white font-semibold px-7 py-4 text-sm sm:text-base transition-all shadow-[4px_4px_0px_#111215] dark:shadow-[4px_4px_0px_#F2B705] hover:shadow-[2px_2px_0px_#111215] dark:hover:shadow-[2px_2px_0px_#F2B705] hover:translate-x-[2px] hover:translate-y-[2px]"
                >
                  <ChatBubbleLeftRightIcon class="size-5" />
                  <span>Agendar por WhatsApp</span>
                  <ArrowRightIcon class="size-4" />
                </a>

                <a
                  :href="`tel:${TELEFONO_TEL}`"
                  class="inline-flex items-center justify-center gap-2.5 bg-[#FCFBF8] dark:bg-[#0D1B36] hover:bg-[#111215] dark:hover:bg-[#F2B705] hover:text-white dark:hover:text-[#071124] text-[#111215] dark:text-white border-2 border-[#111215] dark:border-[#3B82F6] dark:hover:border-[#F2B705] font-mono-tech font-bold px-6 py-3.5 text-sm sm:text-base transition-colors group"
                >
                  <PhoneIcon class="size-4 text-[#1145B5] dark:text-[#F2B705] dark:group-hover:text-[#071124] transition-colors" />
                  <span>{{ TELEFONO_DISPLAY }}</span>
                </a>
              </div>

              <!-- Micro-barra de confianza inferior -->
              <div class="gsap-hero-actions mt-8 pt-6 border-t border-[#D8D3C8] dark:border-[#1E3A6E] flex flex-wrap items-center gap-x-6 gap-y-2 text-xs font-mono-tech text-[#575962] dark:text-[#8BA3C7]">
                <a href="#servicios" class="inline-flex items-center gap-1.5 text-[#111215] dark:text-[#60A5FA] font-semibold hover:text-[#1145B5] dark:hover:text-[#F2B705] transition-colors">
                  <span>Ver servicios disponibles</span>
                  <ArrowRightIcon class="size-3.5" />
                </a>
                <span class="hidden sm:inline text-[#D8D3C8] dark:text-[#1E3A6E]">/</span>
                <span>Lun–Vie 8:00 AM – 6:00 PM</span>
                <span class="hidden sm:inline text-[#D8D3C8] dark:text-[#1E3A6E]">/</span>
                <span>Sáb 8:00 AM – 2:00 PM</span>
              </div>
            </div>

            <!-- Columna Derecha: Dossier Técnico de Recepción (5 cols) -->
            <div class="gsap-hero-dossier lg:col-span-5">
              <div class="bg-[#FCFBF8] dark:bg-[#0D1B36] border-2 border-[#111215] dark:border-[#3B82F6] shadow-[8px_8px_0px_#111215] dark:shadow-[8px_8px_0px_#F2B705] overflow-hidden">
                <!-- Cabezal Obsidian / Deep Navy -->
                <div class="bg-[#111215] dark:bg-[#040B18] text-white px-5 py-3.5 flex items-center justify-between gap-3 border-b dark:border-[#1E3A6E]">
                  <div class="flex items-center gap-2 font-mono-tech text-[11px] tracking-[0.12em] uppercase">
                    <ShieldCheckIcon class="size-4 text-[#F2B705]" />
                    <span>Protocolo de Recepción</span>
                  </div>
                  <div class="inline-flex items-center gap-1 px-2.5 py-0.5 bg-[#F2B705] text-[#111215] font-mono-tech text-[11px] font-bold">
                    <StarIcon class="size-3.5" />
                    <span>4.9/5 Clientes</span>
                  </div>
                </div>

                <!-- Cuerpo del Dossier -->
                <div class="p-6">
                  <div class="flex items-start justify-between gap-4 pb-5 border-b border-[#D8D3C8] dark:border-[#1E3A6E]">
                    <div>
                      <h2 class="font-display font-bold text-xl text-[#111215] dark:text-white leading-tight">
                        Recepción y Servicio Garantizado
                      </h2>
                      <p class="text-xs sm:text-sm text-[#4D5059] dark:text-[#B6C4DC] mt-1">
                        Inspección de seguridad en 25 puntos clave de tu automóvil
                      </p>
                    </div>
                    <span class="font-mono-tech text-[11px] font-bold px-2 py-1 bg-[#1145B5]/10 dark:bg-[#1E5AF0]/25 text-[#1145B5] dark:text-[#60A5FA] dark:border dark:border-[#3B82F6]/40 shrink-0">
                      25 PTS
                    </span>
                  </div>

                  <div class="divide-y divide-[#E5E0D5] dark:divide-[#1E3A6E]">
                    <div
                      v-for="punto in puntosInspeccion"
                      :key="punto.codigo"
                      class="py-4 flex items-start gap-3.5"
                    >
                      <span class="font-mono-tech text-[10px] font-bold px-1.5 py-0.5 bg-[#111215] dark:bg-[#F2B705] text-[#F2B705] dark:text-[#071124] shrink-0 mt-0.5">
                        {{ punto.codigo }}
                      </span>
                      <div>
                        <div class="font-display font-bold text-sm text-[#111215] dark:text-white">
                          {{ punto.titulo }}
                        </div>
                        <p class="text-xs text-[#575962] dark:text-[#B6C4DC] mt-0.5 leading-relaxed">
                          {{ punto.descripcion }}
                        </p>
                      </div>
                    </div>
                  </div>

                  <div class="mt-2 pt-4 border-t border-dashed border-[#111215]/25 dark:border-[#3B82F6]/40 flex items-center justify-between text-[11px] font-mono-tech text-[#575962] dark:text-[#8BA3C7]">
                    <span class="uppercase tracking-wider">Estándar Renault</span>
                    <span class="font-semibold text-[#1145B5] dark:text-[#F2B705]">GARANTÍA POR ESCRITO</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ======================================================== -->
      <!-- BANDA DE TELEMETRÍA OSCURA (MÉTRICAS)                    -->
      <!-- ======================================================== -->
      <section class="gsap-metricas-band bg-blueprint-dark text-[#F4F2EC] border-y-2 border-[#111215] dark:border-[#1E3A6E]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 divide-y lg:divide-y-0 sm:divide-x divide-white/10 dark:divide-[#1E3A6E]">
            <div
              v-for="metrica in metricas"
              :key="metrica.etiqueta"
              class="gsap-metrica-item py-8 sm:py-10 px-4 sm:px-6 first:pl-0 last:pr-0 flex flex-col justify-between"
            >
              <div class="flex items-center justify-between mb-4">
                <span class="font-mono-tech text-[11px] text-[#F2B705] tracking-widest">{{ metrica.codigo }}</span>
                <span class="size-1.5 bg-[#1145B5] dark:bg-[#3B82F6]"></span>
              </div>
              <div>
                <div class="font-display font-extrabold text-3xl sm:text-5xl tracking-tight text-white leading-none">
                  {{ metrica.valor }}<span v-if="metrica.sufijo" class="text-lg sm:text-2xl text-[#F2B705] ml-1.5 font-bold">{{ metrica.sufijo }}</span>
                </div>
                <div class="mt-3 text-sm font-semibold text-white">{{ metrica.etiqueta }}</div>
                <div class="mt-0.5 text-xs text-white/60 dark:text-[#8BA3C7] leading-snug">{{ metrica.detalle }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ======================================================== -->
      <!-- 01 · QUÉ HACEMOS (LAYOUT EDITORIAL ASIMÉTRICO)           -->
      <!-- ======================================================== -->
      <section id="que-hacemos" class="gsap-pilares-section py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">
            <!-- Columna Sticky Izquierda -->
            <div class="lg:col-span-5 lg:sticky lg:top-28">
              <div class="font-mono-tech text-xs font-bold uppercase tracking-[0.16em] text-[#1145B5] dark:text-[#F2B705] flex items-center gap-2">
                <span>01</span>
                <span class="w-8 h-px bg-[#1145B5] dark:bg-[#F2B705]"></span>
                <span>Nuestra Especialidad</span>
              </div>
              <h2 class="mt-4 font-display font-extrabold text-3xl sm:text-5xl text-[#111215] dark:text-white tracking-tight leading-[1.03]">
                Taller mecánico automotriz experto en Renault
              </h2>
              <p class="mt-5 text-sm sm:text-base text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed">
                No somos un taller genérico. En Taller Lutecia dedicamos nuestra herramienta, escáner automotriz y más de 15 años de experiencia exclusivamente a diagnosticar y arreglar autos Renault.
              </p>

              <div class="mt-8 inline-flex items-center gap-2.5 px-4 py-2.5 bg-[#111215] dark:bg-[#0D1B36] dark:border dark:border-[#3B82F6] text-white text-xs font-mono-tech uppercase tracking-wider">
                <CheckCircleIcon class="size-4 text-[#F2B705]" />
                <span>Estándar Renault Certificado</span>
              </div>
            </div>

            <!-- Columna Derecha: Especificaciones Técnicas -->
            <div class="lg:col-span-7 space-y-5">
              <article
                v-for="pilar in pilares"
                :key="pilar.titulo"
                class="gsap-pilar-item group bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/15 dark:border-[#1E3A6E] hover:border-[#1145B5] dark:hover:border-[#F2B705] p-6 sm:p-8 transition-colors relative"
              >
                <div class="absolute left-0 top-0 bottom-0 w-1 bg-[#D8D3C8] dark:bg-[#1E3A6E] group-hover:bg-[#1145B5] dark:group-hover:bg-[#F2B705] transition-colors"></div>
                <div class="flex flex-col sm:flex-row sm:items-start gap-5">
                  <div class="flex items-center justify-between sm:flex-col sm:items-start gap-3 shrink-0">
                    <span class="font-mono-tech text-xs font-bold text-[#767A85] dark:text-[#F2B705]">{{ pilar.numero }}</span>
                    <div class="size-12 bg-[#F4F2EC] dark:bg-[#071124] border border-[#D8D3C8] dark:border-[#2B5094] group-hover:bg-[#1145B5] dark:group-hover:bg-[#1E5AF0] group-hover:border-[#1145B5] dark:group-hover:border-[#1E5AF0] group-hover:text-white text-[#1145B5] dark:text-[#60A5FA] flex items-center justify-center transition-colors">
                      <component :is="pilar.icono" class="size-6" />
                    </div>
                  </div>
                  <div class="flex-1">
                    <h3 class="font-display font-bold text-xl sm:text-2xl text-[#111215] dark:text-white leading-snug">
                      {{ pilar.titulo }}
                    </h3>
                    <p class="mt-2.5 text-sm text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed">
                      {{ pilar.descripcion }}
                    </p>
                  </div>
                </div>
              </article>
            </div>
          </div>
        </div>
      </section>

      <!-- ======================================================== -->
      <!-- 02 · CATÁLOGO DE SERVICIOS (MATRIZ ARQUITECTÓNICA)       -->
      <!-- ======================================================== -->
      <section id="servicios" class="gsap-servicios-section py-20 sm:py-28 border-t border-[#D8D3C8] dark:border-[#1E3A6E] bg-[#EAE6DC]/55 dark:bg-[#0A162D]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-end mb-14">
            <div class="lg:col-span-7">
              <div class="font-mono-tech text-xs font-bold uppercase tracking-[0.16em] text-[#1145B5] dark:text-[#F2B705] flex items-center gap-2">
                <span>02</span>
                <span class="w-8 h-px bg-[#1145B5] dark:bg-[#F2B705]"></span>
                <span>Catálogo de Servicios</span>
              </div>
              <h2 class="mt-4 font-display font-extrabold text-3xl sm:text-5xl text-[#111215] dark:text-white tracking-tight leading-[1.03]">
                Servicios de reparación de autos, afinación y mecánica general
              </h2>
            </div>
            <div class="lg:col-span-5">
              <p class="text-sm sm:text-base text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed">
                Desde cambio de aceite, afinación y frenos hasta reparación de transmisiones, clutch, suspensión y banda de tiempo con mano de obra garantizada.
              </p>
            </div>
          </div>

          <!-- Matriz 2x3 con inversión al hacer hover -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 border-t border-l border-[#111215]/20 dark:border-[#1E3A6E] bg-[#FCFBF8] dark:bg-[#0D1B36]">
            <article
              v-for="servicio in servicios"
              :key="servicio.nombre"
              class="gsap-servicio-item group border-r border-b border-[#111215]/20 dark:border-[#1E3A6E] p-7 sm:p-8 flex flex-col justify-between transition-colors duration-300 hover:bg-[#111215] dark:hover:bg-[#1145B5] hover:text-[#F4F2EC]"
            >
              <div>
                <div class="flex items-center justify-between gap-3 mb-6">
                  <span class="font-mono-tech text-xs font-bold text-[#767A85] dark:text-[#60A5FA] group-hover:text-white/60 dark:group-hover:text-white/80">
                    SRV-{{ servicio.numero }}
                  </span>
                  <span
                    :class="[
                      'font-mono-tech text-[10px] font-bold uppercase tracking-wider px-2.5 py-1 transition-colors',
                      servicio.destacado
                        ? 'bg-[#F2B705] text-[#111215]'
                        : 'bg-[#F4F2EC] dark:bg-[#132952] text-[#111215] dark:text-[#60A5FA] border border-[#D8D3C8] dark:border-[#2B5094] group-hover:bg-white/10 group-hover:text-white group-hover:border-white/20'
                    ]"
                  >
                    {{ servicio.badge }}
                  </span>
                </div>

                <h3 class="font-display font-bold text-xl sm:text-2xl text-[#111215] dark:text-white group-hover:text-white leading-snug transition-colors">
                  {{ servicio.nombre }}
                </h3>

                <p class="mt-3 text-sm text-[#4D5059] dark:text-[#B6C4DC] group-hover:text-white/80 leading-relaxed transition-colors">
                  {{ servicio.descripcion }}
                </p>
              </div>

              <div class="mt-8 pt-4 border-t border-[#E5E0D5] dark:border-[#1E3A6E] group-hover:border-white/20 flex items-center justify-between gap-3 text-xs transition-colors">
                <span class="inline-flex items-center gap-1.5 font-mono-tech font-semibold text-[#1145B5] dark:text-[#F2B705] group-hover:text-[#F2B705]">
                  <CheckCircleIcon class="size-4" />
                  <span>Garantizado</span>
                </span>
                <a
                  :href="buildWhatsappUrl(`Hola Taller Lutecia, me gustaría cotizar el servicio de ${servicio.nombre} para mi auto Renault.`)"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1 font-semibold text-[#111215] dark:text-white group-hover:text-white hover:underline"
                >
                  <span>Cotizar</span>
                  <ArrowUpRightIcon class="size-3.5" />
                </a>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- ======================================================== -->
      <!-- 03 · CARROS QUE RECIBIMOS (DIRECTORIO RENAULT)           -->
      <!-- ======================================================== -->
      <section id="vehiculos" class="py-20 sm:py-28 border-t border-[#D8D3C8] dark:border-[#1E3A6E]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-end mb-10">
            <div class="lg:col-span-7">
              <div class="font-mono-tech text-xs font-bold uppercase tracking-[0.16em] text-[#1145B5] dark:text-[#F2B705] flex items-center gap-2">
                <span>03</span>
                <span class="w-8 h-px bg-[#1145B5] dark:bg-[#F2B705]"></span>
                <span>Gama Atendida</span>
              </div>
              <h2 class="mt-4 font-display font-extrabold text-3xl sm:text-5xl text-[#111215] dark:text-white tracking-tight leading-[1.03]">
                Modelos Renault que reparamos y afinamos
              </h2>
            </div>
            <div class="lg:col-span-5">
              <p class="text-sm sm:text-base text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed">
                Contamos con especificaciones técnicas, torques de apriete y diagramas eléctricos para arreglar todos estos modelos Renault:
              </p>
            </div>
          </div>

          <!-- Filtros de categoría -->
          <div class="flex flex-wrap items-center gap-2 pb-8 mb-8 border-b border-[#D8D3C8] dark:border-[#1E3A6E]">
            <button
              v-for="cat in categorias"
              :key="cat.id"
              type="button"
              @click="categoriaFiltro = cat.id"
              :class="[
                'px-4 py-2.5 text-xs sm:text-sm font-semibold transition-all cursor-pointer inline-flex items-center gap-2 border',
                categoriaFiltro === cat.id
                  ? 'bg-[#111215] dark:bg-[#1E5AF0] text-white border-[#111215] dark:border-[#3B82F6]'
                  : 'bg-[#FCFBF8] dark:bg-[#0D1B36] text-[#4D5059] dark:text-[#B6C4DC] border-[#D8D3C8] dark:border-[#1E3A6E] hover:border-[#111215] dark:hover:border-[#F2B705] hover:text-[#111215] dark:hover:text-white'
              ]"
            >
              <span>{{ cat.nombre }}</span>
              <span
                :class="[
                  'font-mono-tech text-[10px] px-1.5 py-0.5',
                  categoriaFiltro === cat.id
                    ? 'bg-[#F2B705] text-[#111215] font-bold'
                    : 'bg-[#EAE6DC] dark:bg-[#071124] text-[#575962] dark:text-[#60A5FA]'
                ]"
              >
                {{ contarCategoria(cat.id) }}
              </span>
            </button>
          </div>

          <!-- Grid de Modelos -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
            <article
              v-for="auto in vehiculosFiltrados"
              :key="auto.nombre"
              class="group bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/15 dark:border-[#1E3A6E] hover:border-[#1145B5] dark:hover:border-[#F2B705] p-5 flex flex-col justify-between transition-all hover:-translate-y-0.5 hover:shadow-[4px_4px_0px_#1145B5] dark:hover:shadow-[4px_4px_0px_#F2B705]"
            >
              <div>
                <div class="flex items-center justify-between gap-2 mb-3">
                  <span class="font-mono-tech text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 bg-[#EAE6DC] dark:bg-[#132952] text-[#111215] dark:text-[#F2B705]">
                    {{ auto.icono }}
                  </span>
                  <span class="font-mono-tech text-[11px] font-semibold text-[#1145B5] dark:text-[#60A5FA]">
                    {{ auto.años }}
                  </span>
                </div>

                <h3 class="font-display font-extrabold text-xl text-[#111215] dark:text-white group-hover:text-[#1145B5] dark:group-hover:text-[#F2B705] transition-colors">
                  {{ auto.nombre }}
                </h3>
                <p class="text-xs text-[#575962] dark:text-[#B6C4DC] mt-1">
                  {{ auto.descripcion }}
                </p>
              </div>

              <div class="mt-5 pt-3.5 border-t border-[#E5E0D5] dark:border-[#1E3A6E] flex items-center justify-between gap-2">
                <span class="text-[11px] text-[#767A85] dark:text-[#7D93B8] truncate">
                  {{ auto.servicios }}
                </span>
                <a
                  :href="buildWhatsappUrl(`Hola Taller Lutecia, me gustaría cotizar un servicio para mi Renault ${auto.nombre} (${auto.años}).`)"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="shrink-0 font-mono-tech text-[11px] font-bold uppercase text-[#111215] dark:text-[#60A5FA] hover:text-[#1145B5] dark:hover:text-[#F2B705] inline-flex items-center gap-0.5"
                  :title="`Cotizar Renault ${auto.nombre} por WhatsApp`"
                >
                  <span>Cotizar</span>
                  <ArrowUpRightIcon class="size-3.5" />
                </a>
              </div>
            </article>
          </div>

          <!-- Nota para modelos especiales -->
          <div class="mt-10 p-5 sm:p-6 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#D8D3C8] dark:border-[#1E3A6E] flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <p class="text-sm text-[#4D5059] dark:text-[#B6C4DC]">
              ¿Tienes un modelo Renault no listado o una edición especial?
            </p>
            <a
              :href="buildWhatsappUrl('Hola Taller Lutecia, tengo un auto Renault y quisiera consultar sobre un servicio especial.')"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 font-semibold text-sm text-[#1145B5] dark:text-[#F2B705] hover:text-[#0B3591] dark:hover:text-[#ffd23f] shrink-0"
            >
              <span>Pregúntanos por WhatsApp</span>
              <ArrowRightIcon class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- ======================================================== -->
      <!-- 04 · PREGUNTAS FRECUENTES                                -->
      <!-- ======================================================== -->
      <section id="preguntas-frecuentes" class="gsap-faq-section py-20 sm:py-28 border-t border-[#D8D3C8] dark:border-[#1E3A6E] bg-[#EAE6DC]/45 dark:bg-[#0A162D]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">
            <!-- Columna Izquierda -->
            <div class="lg:col-span-5">
              <div class="font-mono-tech text-xs font-bold uppercase tracking-[0.16em] text-[#1145B5] dark:text-[#F2B705] flex items-center gap-2">
                <span>04</span>
                <span class="w-8 h-px bg-[#1145B5] dark:bg-[#F2B705]"></span>
                <span>Dudas Comunes</span>
              </div>
              <h2 class="mt-4 font-display font-extrabold text-3xl sm:text-4xl text-[#111215] dark:text-white tracking-tight leading-[1.05]">
                Preguntas frecuentes sobre reparación y servicio de tu auto
              </h2>
              <p class="mt-4 text-sm sm:text-base text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed">
                Resolvemos lo más consultado sobre afinaciones, escaneo Check Engine, cambio de banda de tiempo y garantía en Taller Lutecia.
              </p>

              <!-- Tarjeta de referencia rápida de kilometraje -->
              <div class="mt-8 grid grid-cols-2 gap-3">
                <div class="p-4 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/15 dark:border-[#1E3A6E]">
                  <div class="font-mono-tech text-lg font-bold text-[#1145B5] dark:text-[#F2B705]">10,000 km</div>
                  <div class="text-xs font-semibold text-[#111215] dark:text-white mt-1">Afinación y Aceite</div>
                  <div class="text-[11px] text-[#575962] dark:text-[#8BA3C7] mt-0.5">o cada 6 meses</div>
                </div>
                <div class="p-4 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/15 dark:border-[#1E3A6E]">
                  <div class="font-mono-tech text-lg font-bold text-[#1145B5] dark:text-[#F2B705]">60,000 km</div>
                  <div class="text-xs font-semibold text-[#111215] dark:text-white mt-1">Kit de Distribución</div>
                  <div class="text-[11px] text-[#575962] dark:text-[#8BA3C7] mt-0.5">o cada 4 años</div>
                </div>
              </div>
            </div>

            <!-- Columna Derecha: Acordeón -->
            <div class="lg:col-span-7 border-t border-[#111215]/20 dark:border-[#1E3A6E]">
              <article
                v-for="(item, idx) in preguntasFrecuentes"
                :key="item.pregunta"
                class="gsap-faq-item border-b border-[#111215]/20 dark:border-[#1E3A6E]"
              >
                <button
                  type="button"
                  @click="toggleFaq(idx)"
                  :aria-expanded="faqAbierta === idx"
                  class="w-full py-5 text-left flex items-start justify-between gap-4 cursor-pointer group"
                >
                  <div class="flex items-start gap-4">
                    <span class="font-mono-tech text-xs font-bold text-[#1145B5] dark:text-[#60A5FA] mt-1 shrink-0">
                      0{{ idx + 1 }}
                    </span>
                    <h3 class="font-display font-bold text-base sm:text-lg text-[#111215] dark:text-white group-hover:text-[#1145B5] dark:group-hover:text-[#F2B705] transition-colors leading-snug">
                      {{ item.pregunta }}
                    </h3>
                  </div>
                  <span class="size-7 shrink-0 bg-[#FCFBF8] dark:bg-[#0D1B36] border border-[#111215]/20 dark:border-[#2B5094] flex items-center justify-center text-[#111215] dark:text-[#F2B705] group-hover:border-[#1145B5] dark:group-hover:border-[#F2B705] group-hover:text-[#1145B5] dark:group-hover:text-[#F2B705] transition-colors">
                    <MinusIcon v-if="faqAbierta === idx" class="size-4" />
                    <PlusIcon v-else class="size-4" />
                  </span>
                </button>
                <div
                  v-show="faqAbierta === idx"
                  class="pb-6 pl-9 pr-4 text-sm text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed"
                >
                  {{ item.respuesta }}
                </div>
              </article>
            </div>
          </div>
        </div>
      </section>

      <!-- ======================================================== -->
      <!-- 05 · CONTACTO Y COTIZACIÓN WHATSAPP (BANDA OSCURA)       -->
      <!-- ======================================================== -->
      <section id="contacto" class="gsap-contacto-section bg-blueprint-dark text-[#F4F2EC] py-20 sm:py-28 border-t-2 border-[#111215] dark:border-[#1E3A6E]">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">
            <!-- Columna Izquierda: Datos del Taller -->
            <div class="gsap-contacto-item lg:col-span-5 flex flex-col justify-between space-y-8">
              <div>
                <div class="font-mono-tech text-xs font-bold uppercase tracking-[0.16em] text-[#F2B705] flex items-center gap-2">
                  <span>05</span>
                  <span class="w-8 h-px bg-[#F2B705]"></span>
                  <span>Visítanos o Escríbenos</span>
                </div>
                <h2 class="mt-4 font-display font-extrabold text-3xl sm:text-5xl text-white tracking-tight leading-[1.03]">
                  Agenda tu servicio en Taller Lutecia
                </h2>
                <p class="mt-4 text-sm sm:text-base text-white/70 dark:text-[#B6C4DC] leading-relaxed">
                  Cotiza por WhatsApp en segundos o agenda tu cita de revisión y diagnóstico directamente con nuestros especialistas.
                </p>
              </div>

              <!-- Ficha de Contacto -->
              <div class="divide-y divide-white/10 dark:divide-[#1E3A6E] border-y border-white/10 dark:border-[#1E3A6E]">
                <div class="py-5 flex items-start gap-4">
                  <MapPinIcon class="size-5 text-[#F2B705] shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-mono-tech text-[11px] uppercase tracking-wider text-white/50 dark:text-[#60A5FA]">Dirección de Taller Lutecia</h3>
                    <address class="not-italic text-sm text-white mt-1 leading-relaxed">
                      {{ DIRECCION_COMPLETA }}
                    </address>
                  </div>
                </div>

                <div class="py-5 flex items-start gap-4">
                  <PhoneIcon class="size-5 text-[#F2B705] shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-mono-tech text-[11px] uppercase tracking-wider text-white/50 dark:text-[#60A5FA]">Teléfono y WhatsApp</h3>
                    <p class="text-xs text-white/65 dark:text-[#B6C4DC] mt-0.5">Llamadas y atención inmediata:</p>
                    <a
                      :href="`tel:${TELEFONO_TEL}`"
                      class="inline-block mt-1 font-mono-tech text-2xl font-bold text-[#F2B705] hover:underline"
                    >
                      {{ TELEFONO_DISPLAY }}
                    </a>
                  </div>
                </div>

                <div class="py-5 flex items-start gap-4">
                  <ClockIcon class="size-5 text-[#F2B705] shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-mono-tech text-[11px] uppercase tracking-wider text-white/50 dark:text-[#60A5FA]">Horarios de Servicio</h3>
                    <div class="text-sm text-white/80 dark:text-[#B6C4DC] mt-1 space-y-1">
                      <div>Lunes a Viernes: <span class="text-white font-semibold">8:00 AM – 6:00 PM</span></div>
                      <div>Sábados: <span class="text-white font-semibold">8:00 AM – 2:00 PM</span></div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Botones Directos -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <a
                  :href="`tel:${TELEFONO_TEL}`"
                  class="flex items-center justify-center gap-2 bg-white/5 dark:bg-[#0D1B36] hover:bg-white/10 dark:hover:bg-[#132952] border border-white/20 dark:border-[#3B82F6] px-5 py-3.5 text-sm font-semibold text-white transition-colors"
                >
                  <PhoneIcon class="size-4 text-[#F2B705]" />
                  <span>Llamar Ahora</span>
                </a>
                <a
                  :href="buildWhatsappUrl('Hola Taller Lutecia, deseo agendar una cita para mi auto Renault.')"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 bg-[#F2B705] hover:bg-[#dca604] px-5 py-3.5 text-sm font-bold text-[#111215] transition-colors"
                >
                  <ChatBubbleLeftRightIcon class="size-4" />
                  <span>WhatsApp Directo</span>
                </a>
              </div>
            </div>

            <!-- Columna Derecha: Formulario -->
            <div class="gsap-contacto-item lg:col-span-7 bg-[#FCFBF8] dark:bg-[#0D1B36] text-[#111215] dark:text-[#F1F5FB] border-2 border-[#F2B705] p-6 sm:p-10 shadow-[8px_8px_0px_rgba(242,183,5,0.22)] dark:shadow-[8px_8px_0px_#1E5AF0]">
              <div class="flex flex-wrap items-center justify-between gap-2 pb-5 border-b border-[#D8D3C8] dark:border-[#1E3A6E]">
                <span class="font-mono-tech text-[11px] font-bold uppercase tracking-wider text-[#1145B5] dark:text-[#F2B705]">
                  Cotización Inmediata por WhatsApp
                </span>
                <span class="font-mono-tech text-[11px] text-[#575962] dark:text-[#60A5FA]">
                  {{ TELEFONO_DISPLAY }}
                </span>
              </div>

              <h3 class="mt-5 font-display font-extrabold text-2xl sm:text-3xl text-[#111215] dark:text-white tracking-tight">
                Solicita tu presupuesto sin compromiso
              </h3>
              <p class="mt-2 text-xs sm:text-sm text-[#4D5059] dark:text-[#B6C4DC] leading-relaxed">
                Llena estos datos rápidos y se abrirá tu mensaje estructurado directamente en el WhatsApp oficial de Taller Lutecia.
              </p>

              <form @submit.prevent="enviarCotizacionWhatsapp" class="mt-6 space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="cot-nombre" class="block font-mono-tech text-[11px] font-bold text-[#111215] dark:text-[#60A5FA] uppercase tracking-wider mb-1.5">
                      Tu Nombre
                    </label>
                    <input
                      id="cot-nombre"
                      v-model="cotizacion.nombre"
                      type="text"
                      required
                      placeholder="Ej. Carlos Mendoza"
                      class="w-full bg-[#F4F2EC] dark:bg-[#071124] border border-[#111215]/25 dark:border-[#2B5094] px-4 py-3 text-sm text-[#111215] dark:text-white placeholder:text-[#767A85] dark:placeholder:text-[#647DA6] focus:border-[#1145B5] dark:focus:border-[#F2B705] focus:bg-white dark:focus:bg-[#040B18] outline-none transition-colors"
                    />
                  </div>
                  <div>
                    <label for="cot-modelo" class="block font-mono-tech text-[11px] font-bold text-[#111215] dark:text-[#60A5FA] uppercase tracking-wider mb-1.5">
                      Modelo y Año
                    </label>
                    <input
                      id="cot-modelo"
                      v-model="cotizacion.modelo"
                      type="text"
                      required
                      placeholder="Ej. Renault Duster 2020"
                      class="w-full bg-[#F4F2EC] dark:bg-[#071124] border border-[#111215]/25 dark:border-[#2B5094] px-4 py-3 text-sm text-[#111215] dark:text-white placeholder:text-[#767A85] dark:placeholder:text-[#647DA6] focus:border-[#1145B5] dark:focus:border-[#F2B705] focus:bg-white dark:focus:bg-[#040B18] outline-none transition-colors"
                    />
                  </div>
                </div>

                <div>
                  <label for="cot-servicio" class="block font-mono-tech text-[11px] font-bold text-[#111215] dark:text-[#60A5FA] uppercase tracking-wider mb-1.5">
                    Servicio que Necesitas
                  </label>
                  <select
                    id="cot-servicio"
                    v-model="cotizacion.servicio"
                    class="w-full bg-[#F4F2EC] dark:bg-[#071124] border border-[#111215]/25 dark:border-[#2B5094] px-4 py-3 text-sm text-[#111215] dark:text-white focus:border-[#1145B5] dark:focus:border-[#F2B705] focus:bg-white dark:focus:bg-[#040B18] outline-none cursor-pointer transition-colors"
                  >
                    <option v-for="op in opcionesServicios" :key="op" :value="op">{{ op }}</option>
                  </select>
                </div>

                <div>
                  <label for="cot-mensaje" class="block font-mono-tech text-[11px] font-bold text-[#111215] dark:text-[#60A5FA] uppercase tracking-wider mb-1.5">
                    Síntomas o Comentarios
                  </label>
                  <textarea
                    id="cot-mensaje"
                    v-model="cotizacion.mensaje"
                    rows="3"
                    placeholder="Cuéntanos brevemente qué falla presenta tu auto o qué mantenimiento buscas..."
                    class="w-full bg-[#F4F2EC] dark:bg-[#071124] border border-[#111215]/25 dark:border-[#2B5094] px-4 py-3 text-sm text-[#111215] dark:text-white placeholder:text-[#767A85] dark:placeholder:text-[#647DA6] focus:border-[#1145B5] dark:focus:border-[#F2B705] focus:bg-white dark:focus:bg-[#040B18] outline-none resize-none transition-colors"
                  ></textarea>
                </div>

                <button
                  type="submit"
                  class="w-full py-4 px-6 bg-[#1145B5] dark:bg-[#1E5AF0] hover:bg-[#0B3591] dark:hover:bg-[#3B74FF] text-white font-semibold text-sm sm:text-base transition-all shadow-[4px_4px_0px_#111215] dark:shadow-[4px_4px_0px_#F2B705] hover:shadow-[2px_2px_0px_#111215] dark:hover:shadow-[2px_2px_0px_#F2B705] hover:translate-x-[2px] hover:translate-y-[2px] flex items-center justify-center gap-2.5 cursor-pointer"
                >
                  <ChatBubbleLeftRightIcon class="size-5" />
                  <span>Enviar Cotización por WhatsApp</span>
                  <ArrowRightIcon class="size-4" />
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- ======================================================== -->
    <!-- FOOTER ARQUITECTÓNICO                                    -->
    <!-- ======================================================== -->
    <footer class="bg-[#0B0C0E] dark:bg-[#030812] text-white/65 border-t border-white/10 dark:border-[#1E3A6E] pt-10 pb-[calc(2rem+env(safe-area-inset-bottom))] text-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-6 text-center sm:text-left">
        <div class="flex items-center gap-3">
          <div class="size-8 bg-[#1145B5] dark:bg-[#1E5AF0] flex items-center justify-center shrink-0">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 66 86" class="size-4 fill-white">
              <path d="m52.3 43-23 43H23L0 43 22.9 0h6.5L6.5 43l19.6 36.9L45.7 43 34.3 21.5l3.3-6.1L52.3 43zM42.5 0h-6.6L13.1 43l14.7 27.6 3.2-6.1L19.6 43 39.2 6l19.6 37-22.9 43h6.6l22.8-43L42.5 0z" />
            </svg>
          </div>
          <div>
            <span class="font-display font-bold text-white tracking-wide">SERVICIO RENAULT LUTECIA</span>
            <span class="mx-2 text-white/30">·</span>
            <span>+15 Años de Experiencia</span>
          </div>
        </div>

        <div class="font-mono-tech text-[11px]">
          © {{ new Date().getFullYear() }} Taller Especializado Lutecia. Todos los derechos reservados.
        </div>

        <div class="flex items-center gap-4 font-mono-tech text-[11px]">
          <a :href="`tel:${TELEFONO_TEL}`" class="text-white hover:text-[#F2B705] transition-colors">
            Tel: {{ TELEFONO_DISPLAY }}
          </a>
          <span class="text-white/25">|</span>
          <a
            :href="buildWhatsappUrl('Hola Taller Lutecia, necesito información sobre un servicio.')"
            target="_blank"
            rel="noopener noreferrer"
            class="text-white hover:text-[#F2B705] transition-colors"
          >
            WhatsApp
          </a>
        </div>
      </div>
    </footer>

    <!-- ======================================================== -->
    <!-- BOTÓN FLOTANTE BACK TO TOP                               -->
    <!-- ======================================================== -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 translate-y-3"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 translate-y-3"
    >
      <button
        v-if="showBackToTop"
        type="button"
        @click="scrollToTop"
        class="fixed bottom-6 right-6 z-40 size-11 bg-[#111215] dark:bg-[#1E5AF0] hover:bg-[#1145B5] dark:hover:bg-[#F2B705] text-white dark:hover:text-[#071124] border border-white/20 dark:border-[#F2B705] shadow-xl flex items-center justify-center cursor-pointer transition-colors"
        aria-label="Volver arriba"
        title="Volver arriba"
      >
        <ArrowUpIcon class="size-5 stroke-[2.2]" />
      </button>
    </transition>
  </div>
</template>

<style scoped>
* {
  -webkit-tap-highlight-color: transparent;
}
</style>
