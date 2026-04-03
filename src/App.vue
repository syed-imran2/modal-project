<template>
  <h1>{{ title }}</h1>
  <p>Welcome ...</p>
  <teleport to="#modals" v-if="showModal">
    <Modal modaltwo="two" theme="sale" @close="toggleModal">
      <template v-slot:links>
        <a href="#">Sign Up</a>
        <a href="#"> More Info</a>
      </template>
      <h1>Sign up FOR This!!</h1>
      <p>Hello everybody READY to sign up??</p>
    </Modal>
  </teleport>
  <div v-if="showModalTwo">
    <Modal modaltwo="two" @close="toggleModalTwo">
      <template v-slot:modal>
        <h1>Welcome Amigos</h1>
        <p>Its your captain speaking, "GRINGO"</p>
        <a href="#">Click me</a>
      </template>
    </Modal>
  </div>
  <button @click="toggleModal">
    Open Modal
  </button>
  <button @click="toggleModalTwo">
    Open Modal 2
  </button>
</template>

<script>
import Modal from './components/Modal.vue';

export default {
  name: 'App',
  components: { Modal },
  data() {
    return{
      title: 'My first Vue App :)',
      showModal: false,
      showModalTwo: false,
    }
  },
  methods: {
    handleFunction() {
      this.$refs.name.classList.add('active')
      this.$refs.name.focus()
    },
    toggleModal() {
      this.showModal = !this.showModal
    },
    toggleModalTwo() {
      this.showModalTwo = !this.showModalTwo
    }
  }
}
</script>

<style>
#app, #modals {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
h1 {
  border-bottom: 1px solid #ddd;
  display: inline-block;
  padding-bottom: 10px;
}
</style>
