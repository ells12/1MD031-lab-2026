<template>
<div>
    
    <header>
            <h1>Välkommen till BurgerOnline</h1>
        </header>
        
        <main>
        <section id="choose-burger">
            <h2> Välj din burgare</h2>
            <p> Välj din burgare innan du går vidare </p>
            



            <div class="wrapper">
              <Burger v-for="burger in burgers"
                      v-bind:burger="burger"
                      v-bind:key="burger.name"
                      v-on:orderedBurger="addToOrder($event)"/>
                
            
            </div>
      </section>
        



        <section id="customerinfo">
            <h2> Kunduppgifter</h2>
            <p> Fyll i dina uppgifter nedan </p>
                <form>

            <p>
                <label for="fullname">Namn</label><br>
                <input type="text" id="fullname" v-model="fn" required="required" placeholder="För- och efternamn">
            </p>
            <p>
                <label for="email">E-post</label><br>
                <input type="email" id="email" v-model="em" required="required" placeholder="E-postadress">
            </p>
           

        </form>
        <form>
        <p>Kön</p>
            <input type="radio" id="female" v-model="gender" value="female">
            <label for="female">Kvinna</label><br>

            <input type="radio" id="male" v-model="gender" value="male">
            <label for="male">Man</label><br>

            <input type="radio" id="other" v-model="gender" value="other">
            <label for="other">Annat</label><br>

            <input type="radio" id="random" v-model="gender" value="random" checked>
            <label for="random">Vill ej ange</label>
        </form>

        <p>
            <label for="Betalmetod">Betalmetod</label><br>
            <select id="Betalmetod" v-model="Betalmetod">
                <option>Banköverföring</option>
                <option>Kreditkort</option>
                <option>Kontant</option>
                <option selected="selected">Check</option>
            </select>
        </p>

        </section> 

        <div id="map-container">
          <div id="map" v-on:click="setLocation">
            <div id="target"
              v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">
              T
            </div>
          </div> 
        </div>
        
        <button type="submit" v-on:click="placeOrder">
            <img src="/img/cart.png" alt="Shopping Cart" title="Shopping Cart" style="width: 20px">
            Beställ nu! </button>
      
        
            
        </main>
        <footer>
            <p>&copy; BurgerOnline. All rights reserved.</p>
        </footer>
</div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem(name, url, kCal, lactose, gluten) {
  this.name = name;
  this.url = url;
  this.kCal = kCal;
  this.lactose = lactose;
  this.gluten = gluten;
}

const burgerArray = [
  new MenuItem("Nachoburger", "/img/Burger3.jpg", 750, true, true),
  new MenuItem("Onionburger", "/img/Burger2.jpg", 650, false, true),
  new MenuItem("Salladburger", "/img/burgare1.jpg", 550, false, false)
]

console.log(burgerArray)

export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {

      burgers: menu,
      fn: '',
      em: '',
      street: '',
      house: '',
      gender: 'random',
      Betalmetod: 'Check',

      orderedBurgers: {},

      location: { 
        x: 0, y: 0 }
    }
  },


  methods: {

    setLocation: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      this.location.x = event.clientX - 10 - offset.x;
      this.location.y = event.clientY - 10 - offset.y;
    },

    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
        this.location.x = event.clientX - 10 - offset.x;
        this.location.y = event.clientY - 10 - offset.y;
    },

    placeOrder: function () {
      console.log(this.fn, this.em, this.gender, this.Betalmetod, this.orderedBurgers);
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: this.location.x,
                                           y: this.location.y },
                                orderItems: this.orderedBurgers,
                                customer: { name: this.fn, 
                                            email: this.em, 
                                            gender: this.gender, 
                                            payment: this.Betalmetod }
                              }
                 );
    },

    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount;
    }
  }
}
</script>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');

  #map-container {
    width: 1100px;
    height: 400px;
    overflow: scroll;
    margin: 0 auto;
    
}
  #map {
    width: 1920px;
    height: 1078px;
    background: url("/img/polacks.jpg");
    position: relative;
}

#target {
    position: absolute;
    color: #2b2827;
    font-weight: bold;
  
}
body {
    font-size: 14pt;
    font-family: 'Poppins', sans-serif;
    color: #2b2827;
    background-color: #1c1a19;
}

p {
    font-family: 'Poppins', sans-serif;
}

h1 {
    font-family: 'Bebas Neue', sans-serif;
    letter-spacing: 1px;
    font-size: 36pt;
}
main, header, footer, nav ul {
    
    margin: 0 auto 0 auto;
}
main {
    
    
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
    background-image: url("../img/header_blur.jpg");
    background-size: cover;
    background-position: center;
    overflow: hidden;
    margin: 0 20px;
    height: 200px;
    display: flex;
    align-items: center;
    opacity: 0.9;
    border-radius: 12px;
    
}

header h1 {
    color: #f2b705;
    font-size: 45pt;
    padding: 20px;
    width:40rem;
    margin: 0 auto;
    text-align: center;
}

section{
    margin: 20px;
    border-radius: 12px;
}

button {
    margin: 20px;
    padding: 10px 20px;
    background-color: #f2b705;
    color: #2b2827;
    border: none;
    border-radius: 8px;
    font-family: 'Poppins', sans-serif;
    font-weight: 600;

}

button:hover {
    background-color: #ffd24d;
    cursor: pointer;
}

footer {
  margin: 20px;
  
}


nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

.wrapper {
    display: grid;
    grid-template-columns: 33% 33% 33%;
}

.wrapper div {
    text-align: center;
}

.allergen {
    color: #f2b705;
    font-weight: bold;
}
#idname {
    text-transform: uppercase;
}

#choose-burger {
    background-color: rgb(39, 36, 36);
    color: white;
    border: 5px dotted #f2b705;
    padding: 20px;
    
}

#choose-burger img {
    width: 220px;
    height: 300px;
    border-radius: 12px;
    
    
}

#choose-burger div {
    padding: 10px;
    margin: 10px;
    
}

#customerinfo {
    background-color: #efe4d2;
    border: 5px dashed #2b2827;
    padding: 20px;
}


</style>