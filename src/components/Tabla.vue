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
  max-height: 300px;
  overflow-y: auto;
  overflow-x: auto;
  scroll-behavior: smooth;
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
  min-width: 20%;
}

.newIng {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
  min-width: 10%;
}

th {
  background-color: #f2f2f2;
  font-weight: bold;
}

tr:hover {
  background-color: #f5f5f5;
}

@media only screen and (max-width: 767px) {
  .tabla-container {
    max-width: 100%;
  }

  h2 {
    font-size: 1.3rem;
    margin-bottom: 20px;
  }

  table {
    font-size: 0.9rem;
  }
}
</style>
