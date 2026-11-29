<template>
  <div class = "burger-card">
    
    <h3> {{ burger.name }} </h3>
    <img :src = "burger.imgURL">
                
      <div>
        <h4> Description: </h4>
                
        <ul>
          <li>Calories: {{ burger.calories }} kCal</li>
          <li v-if = "burger.isGluten"> Contains <span class = "ingredients"> gluten </span></li>
          <li v-if = "burger.isLactose"> Contains <span class = "ingredients"> lactose </span></li>
        </ul>

        <h4> Ingredients: </h4>
        <ul>
          <li v-for="(item,index) in burger.ingredients":key="index">
            <span class = "ingredients"> {{ item }} </span>
          </li>
        </ul>
      </div>
      <button type = "button" v-on:click = "addOne" > + </button> 
      {{ amountOrdered }}
      <button type = "button" v-on:click = "removeOne"> - </button> 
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
      amountOrdered: 0
    }
  },
  methods: {
    addOne: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered
      })
    },
    removeOne: function() {
      if (this.amountOrdered > 0){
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

.burger-card {  /* behandlar de enstaka korten med vaarje burgare */
  display: flex;
  flex-direction: column;
  border: 4px double white;
  padding: 1.5rem;
  box-sizing: border-box;

}

.burger-card img {  /* behandlar bara bilderna på burgarna */
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 4px;
    margin-bottom: 1rem;

}

.burger-card h3 {
    font-size: 18pt;
    text-align: center;
    margin-top: 0;
    min-height: 3.5rem;
    text-shadow: 4px 4px 4px rgb(227, 13, 220);
}

.ingredients {
    font-weight: bold;
    text-decoration: underline;
    text-shadow: 2px 2px 2px red; 
}

.burger-card button {
  height: 1.5rem;
  width: 1.5rem;
  background-color: rgb(0, 234, 255);
}

</style>