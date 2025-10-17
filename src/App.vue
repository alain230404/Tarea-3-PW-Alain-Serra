<script>
import Formulario from './components/Formulario.vue'
import Tabla from './components/Tabla.vue'

export default {
  name: 'App',
  components: {
    Formulario,
    Tabla
  },
  data() {
    return {
      estudiantes: [
        {
          nombre: 'Alain Jorge',
          apellidos: 'Serra Morejón',
          ci: '04042366901',
          nuevoIngreso: false
        }
      ]
    }
  },
  methods: {
    agregarEstudiante(estudiante) {
      this.estudiantes.push({...estudiante});
    }
  }
}
</script>

<template>
  <div id="app-container">
    <div id="form-section">
      <Formulario 
        :estudiantesExistentes="estudiantes" @agregar-estudiante="agregarEstudiante" 
      />
    </div>
    <div id="table-section">
      <Tabla :estudiantes="estudiantes" />
    </div>
  </div>
</template>

<style scoped>
#app-container {
  padding: 20px;
  display: flex;
  flex-direction: row;
  justify-items: center;
  gap: 50px;
}

#table-section {
  width: calc(100%/2);
  margin-top: 10px;
  padding: 10px;
}

#form-section {
  width: calc(100%/2);
}

@media only screen and (max-width: 767px) {
  #app-container {
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    min-height: 100vh;
  }
  
  #form-section {
    width: 100%;
  }
  
  #table-section {
    margin-top: 0;
    width: 100%;
  }
}
</style>
