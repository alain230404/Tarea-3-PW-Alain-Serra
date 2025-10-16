<template>
  <h2> Listado de Estudiantes </h2>
  <div class="tabla-container">
    <table>
      <thead>
        <tr>
          <th> Nombre </th>
          <th> Apellidos </th>
          <th class="ci"> CI </th>
          <th class="newIng"> ¿Es nuevo ingreso? </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(estudiante, index) in estudiantes" :key="index">
          <td> {{ estudiante.nombre }} </td>
          <td> {{ estudiante.apellidos }} </td>
          <td class="ci"> {{ estudiante.ci }} </td>
          <td class="newIng"> {{ estudiante.nuevoIngreso ? 'Sí' : 'No' }} </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: 'Tabla',
  props: {
    estudiantes: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
.tabla-container {
  margin-top: 20px;
  width: 100%;
  max-height: 425px;
  overflow-y: auto;
}

h2 {
  text-align: center;
  margin: 0;
  width: 100%;
}

table {
  border-collapse: collapse;
  font-size: 1.0rem;
}


th, td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
  min-width: 120px;
}

.newIng {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
  min-width: 200px;
}

th {
  background-color: #f2f2f2;
  font-weight: bold;
}


tr:hover {
  background-color: #f5f5f5;
}

@media (max-width: 600px) {
  .tabla-container {
    max-width: 550px;
    overflow-x: auto;
  }

  table {
    font-size: 0.9rem;
  }

  h2 {
    font-size: 1.3rem;
    margin-bottom: 15px;
  }

  th, td {
    text-align: left;
    border-bottom: 1px solid #ddd;
    max-width: 135px;
  }

  th {
    font-size: 1.0rem;
  }

  .newIng {
    text-align: left;
    border-bottom: 1px solid #ddd;
    min-width: 60px;
  }
}

@media (max-width: 430px) {
  .tabla-container {
    margin-top: 15px;
  }

  h2 {
    font-size: 1.2rem;
    margin-bottom: 15px;
  }

  table {
    font-size: 0.75rem;
    min-width: 385px;
  }

  th, td {
    padding: 8px 10px;
    min-width: 80px;
  }

  .ci {
    min-width: 40px;
    padding: 8px 10px;
  }

  .newIng {
    min-width: 35px;
    padding: 8px 10px;
  }

  th {
    font-size: 0.9rem;
  }
}
</style>
