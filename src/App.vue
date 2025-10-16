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
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: flex-start;
  padding: 20px;
  margin: 0 auto;
  gap: 350px;
  box-sizing: border-box;
}

#table-section {
  margin-top: 40px;
}

@media (max-width: 600px) {
  #app-container {
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    min-height: 100vh;
    gap: 100px;
  }
  
  #form-section {
    width: 550px;
  }
  
  #table-section {
    margin-top: 0;
    max-width: 550px;
  }
}

@media (max-width: 430px) {
  #app-container {
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    min-height: 100vh;
    gap: 100px;
  }
  
  #form-section {
    width: 400px;
  }
  
  #table-section {
    margin-top: 0;
    max-width: 385px;
  }
}
</style>
