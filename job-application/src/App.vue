<script setup>
import { ref, reactive } from 'vue'

const currentTab = ref('form')

const applicants = ref([])

const successMessage = ref('')

const applicant = reactive({
  firstname: '',
  surname: '',
  dob: '',
  address: '',
  phone: '',
  gender: '',
  nationalId: ''
})

function submitApplication() {

  applicants.value.push({
    firstname: applicant.firstname,
    surname: applicant.surname,
    dob: applicant.dob,
    address: applicant.address,
    phone: applicant.phone,
    gender: applicant.gender,
    nationalId: applicant.nationalId
  })

  successMessage.value = 'Application submitted successfully!'

  applicant.firstname = ''
  applicant.surname = ''
  applicant.dob = ''
  applicant.address = ''
  applicant.phone = ''
  applicant.gender = ''
  applicant.nationalId = ''

  setTimeout(() => {
    successMessage.value = ''
  }, 3000)
}
</script>

<template>

<div class="container">

  <h1>Job Application Dashboard</h1>

  <!-- Tabs -->
  <div class="tabs">

    <button
      :class="{ active: currentTab === 'form' }"
      @click="currentTab = 'form'"
    >
      Applicant Form
    </button>

    <button
      :class="{ active: currentTab === 'dashboard' }"
      @click="currentTab = 'dashboard'"
    >
      Administrator Dashboard
    </button>

  </div>

  <!-- Applicant Form -->
  <div v-if="currentTab === 'form'">

    <form @submit.prevent="submitApplication">

      <div class="form-group">
        <label>Firstname</label>
        <input
          type="text"
          v-model="applicant.firstname"
          required
        >
      </div>

      <div class="form-group">
        <label>Surname</label>
        <input
          type="text"
          v-model="applicant.surname"
          required
        >
      </div>

      <div class="form-group">
        <label>Date of Birth</label>
        <input
          type="date"
          v-model="applicant.dob"
          required
        >
      </div>

      <div class="form-group">
        <label>Address</label>

        <textarea
          rows="4"
          v-model="applicant.address"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label>Phone Number</label>

        <input
          type="tel"
          v-model="applicant.phone"
          required
        >
      </div>

      <div class="form-group">

        <label>Gender</label>

        <div class="radio-group">

          <label>
            <input
              type="radio"
              value="Male"
              v-model="applicant.gender"
            >
            Male
          </label>

          <label>
            <input
              type="radio"
              value="Female"
              v-model="applicant.gender"
            >
            Female
          </label>

          <label>
            <input
              type="radio"
              value="Other"
              v-model="applicant.gender"
            >
            Other
          </label>

        </div>

      </div>

      <div class="form-group">

        <label>National ID</label>

        <input
          type="text"
          v-model="applicant.nationalId"
          required
        >

      </div>

      <button type="submit">
        Submit Application
      </button>

    </form>

    <p v-if="successMessage" class="success">
      {{ successMessage }}
    </p>

  </div>

  <!-- Dashboard -->
  <div v-if="currentTab === 'dashboard'">

    <h2>Administrator Dashboard</h2>

    <div v-if="applicants.length === 0">
      <p>No applicants yet.</p>
    </div>

    <table v-else>

      <thead>
        <tr>
          <th>Firstname</th>
          <th>Surname</th>
          <th>DOB</th>
          <th>Phone</th>
          <th>Gender</th>
          <th>National ID</th>
        </tr>
      </thead>

      <tbody>

        <tr
          v-for="(person, index) in applicants"
          :key="index"
        >
          <td>{{ person.firstname }}</td>
          <td>{{ person.surname }}</td>
          <td>{{ person.dob }}</td>
          <td>{{ person.phone }}</td>
          <td>{{ person.gender }}</td>
          <td>{{ person.nationalId }}</td>
        </tr>

      </tbody>

    </table>

  </div>

</div>

</template>