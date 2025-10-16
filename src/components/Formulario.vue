<template>
    <form id="formRegistro" @submit.prevent="agregarEstudiante">
    <h2>Agregar Estudiante</h2>
      <label> Nombre </label>
      <input type="text" v-model="nuevoEstudiante.nombre" @input="validarNombre":class="{ 'error': errorNombre }"
        maxlength="20"
        required>
      <div v-if="errorNombre" class="error-message">{{ errorNombre }}</div>
       
      <label> Apellidos </label>
      <input type="text" v-model="nuevoEstudiante.apellidos" @input="validarApellidos":class="{ 'error': errorApellidos }"
        maxlength="20"
        required>
      <div v-if="errorApellidos" class="error-message">{{ errorApellidos }}</div>
      
      <label> CI </label>
      <input type="text" v-model="nuevoEstudiante.ci" @input="validarCI":class="{ 'error': errorCI }" 
        maxlength="11"
        required>
      <div v-if="errorCI" class="error-message">{{ errorCI }}</div>
      
      <div class="checkbox-container">
        <label> Nuevo Ingreso </label>
        <input type="checkbox" id="nuevoIngreso" v-model="nuevoEstudiante.nuevoIngreso">
      </div>
      
      <button class="submit-btn" type="submit" :disabled="!formularioValido">Agregar Estudiante</button>
    </form>
</template>

<script>
const regex = /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]*$/;
export default {
  name: 'Formulario',
  props: {
    estudiantesExistentes: {
      type: Array,
      default: () => []
    }
  },
  data() {
    return {
      nuevoEstudiante: {
        nombre: '',
        apellidos: '',
        ci: '',
        nuevoIngreso: false
      },
      errorNombre: '',
      errorApellidos: '',
      errorCI: ''
    }
  },
  computed: {
    formularioValido() {
      return this.nuevoEstudiante.nombre && 
             this.nuevoEstudiante.apellidos && 
             this.nuevoEstudiante.ci &&
             !this.errorNombre && 
             !this.errorApellidos && 
             !this.errorCI;
    }
  },
  methods: {
    validarNombre() {
      const valor = this.nuevoEstudiante.nombre;
      if (!regex.test(valor)) {
        this.errorNombre = 'En este campo solo se permiten letras';
        return;
      }
      
      const espacios = valor.match(/\s/g);
      if (espacios && espacios.length > 1) {
        this.errorNombre = 'Este campo solo permite un espacio';
        return;
      }
      
      this.errorNombre = '';
    },
    
    validarApellidos() {
      const valor = this.nuevoEstudiante.apellidos;
      if (!regex.test(valor)) {
        this.errorApellidos = 'En este campo solo se permiten letras';
        return;
      }
      
      const espacios = valor.match(/\s/g);
      if (espacios && espacios.length > 1) {
        this.errorApellidos = 'Este campo solo permite un espacio';
        return;
      }
      
      this.errorApellidos = '';
    },
    
    validarCI() {
      const valor = this.nuevoEstudiante.ci;
      
      const soloNumeros = /^\d*$/;
      if (!soloNumeros.test(valor)) {
        this.errorCI = 'El CI solo puede contener números';
        return;
      }
      
      if (valor.length !== 11 && valor.length > 0) {
        this.errorCI = 'El CI debe tener 11 dígitos';
        return;
      }
      
      if (valor.length === 11) {
        const ciExiste = this.estudiantesExistentes.some(
          estudiante => estudiante.ci === valor
        );
        if (ciExiste) {
          this.errorCI = 'CI ya existe en la lista de estudiantes';
          return;
        }
      }
      
      this.errorCI = '';
    },
    
    agregarEstudiante() {
      this.validarNombre();
      this.validarApellidos();
      this.validarCI();
      
      if (this.formularioValido) {
        this.$emit('agregar-estudiante', {...this.nuevoEstudiante});
        this.nuevoEstudiante = {
          nombre: '',
          apellidos: '',
          ci: '',
          nuevoIngreso: false
        };
        this.errorNombre = '';
        this.errorApellidos = '';
        this.errorCI = '';
      }
    }
  }
}
</script>

<style scoped>
#formRegistro {
  width: 200%;
  max-width: 520px;
  background: white;
  padding: 20px;
  position: relative;
}

label {
  display: flex;
  text-align: left;
  font-size: 1.0rem;
  margin-bottom: 10px;
  color: black;
}

input[type="text"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #918f8f;
  border-radius: 4px;
  font-size: 0.8rem;
  margin-bottom: 5px;
  transition: border-color 0.3s;
}

input[type="text"]:focus {
  outline: none;
}

input[type="text"].error {
  border-color: #ff3860;
  border-width: 2px;
}

.error-message {
  color: #ff3860;
  font-size: 0.8rem;
  margin-bottom: 5px;
  text-align: left;
}

.checkbox-container {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 15px;
}

.checkbox-container label {
  margin-bottom: 0;
  font-weight: normal;
}

.checkbox-container input[type="checkbox"] {
  margin: 0;
  cursor: pointer;
}

.submit-btn {
  width: 35%;
  padding: 10px;
  background-color: blue;
  color: white;
  border: 1px solid transparent;
  border-radius: 4px;
  font-size: 0.9rem;
  cursor: pointer;
  margin-left: 0px;
  margin-top: 10px;
}

.submit-btn:hover:not(:disabled) {
  box-shadow: 0 10px 15px rgba(58, 25, 245, 0.507);
}

.submit-btn:disabled {
  background-color: blue;
  cursor: not-allowed;
  box-shadow: none;
}

@media (max-width: 600px) {
  #formRegistro {
    padding: 0;
  }
  
  h2 {
    font-size: 1.3rem;
    margin-bottom: 20px;
  }
  
  label {
    font-size: 0.95rem;
    margin-bottom: 6px;
  }
  
  input[type="text"] {
    padding: 12px 14px;
    font-size: 15px;
  }
  
  .checkbox-container {
    margin-bottom: 20px;
    gap: 10px;
    padding: 8px 0;
  }
  
  .checkbox-container label {
    font-size: 0.95rem;
  }
  
  .checkbox-container input[type="checkbox"] {
    width: 18px;
    height: 18px;
  }
  
  .submit-btn {
    padding: 14px;
    font-size: 1rem;
  }
  
  .error-message {
    font-size: 0.8rem;
    margin-top: 4px;
  }
}

@media (max-width: 430px) {
  #formRegistro {
    padding: 0;
  }
  
  h2 {
    display: flex;
    margin-left: 110px;
    font-size: 1.2rem;
    margin-bottom: 20px;
  }
  
  label {
    margin-left: 10px;
    font-size: 0.95rem;
    margin-bottom: 6px;
  }
  
  input[type="text"] {
    display: flex;
    margin-left: 10px;
    padding: 8px 10px;
    font-size: 15px;
    width: 65%;
  }
  
  .checkbox-container {
    margin-bottom: 20px;
    gap: 10px;
    padding: 8px 0;
  }
  
  .checkbox-container label {
    font-size: 0.95rem;
  }
  
  .checkbox-container input[type="checkbox"] {
    width: 18px;
    height: 18px;
  }
  
  .submit-btn {
    display: grid;
    margin-left: 100px;
    padding: 10px;
    font-size: 1rem;
  }
  
  .error-message {
    font-size: 0.8rem;
    margin-top: 4px;
  }
}
</style>