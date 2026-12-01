<template>

  <div>
    <h3>{{burger.name}}</h3>
                    <img v-bind:src="burger.img" v-bind:alt="burger.name" >
                    <p>{{burger.kCal}} kCal </p>
                    <dl>
                      <dt>Allergener</dt>
                      <dd>
                      <span class="allergen" v-if="burger.lactose">Laktos </span>
                      <span class="allergen" v-if="burger.gluten">Gluten</span>
                      </dd>
                </dl>

      <div class="counter">          
        <button v-on:click="removeBurger"> - </button>
          <p>Antal: {{amountOrdered}}</p>
        <button v-on:click="addBurger"> + </button>
      </div>
    </div>

    
  
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0,
    }
  },

  methods: {
    addBurger: function () {
      this.amountOrdered +=1;
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered
      });
    },
    removeBurger: function () {
      if(this.amountOrdered > 0){
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered
      });
      }
    }
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
  img {
    width: 220px;
    height: 300px;
    
    
}

div {
    padding: 10px;
    margin: 10px;
    
}

.allergen {
    color: #f2b705;
    font-weight: bold;
}

.counter{
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;

}


</style>