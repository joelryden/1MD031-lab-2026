<template>
    <header>
        <h1> J-Ryde Burgers, where burger meets mouth </h1>
        <img src = "/img/hamster.jpg">
    
    </header>

        <main>
            <section id = "burgers">
                <h2> Select your experience below</h2>
                <h5>All burger options feature exclusive freshly butchered meats </h5>

                <div class = "burger-grid"> 
                    <Burger
                      v-for="burger in burgers"
                      :key="burger.name"
                      :burger="burger"
                      v-on:orderedBurger="addToOrder($event)"
                    />
                </div>
            </section>

            <section id = "contact"> 
                <h2>
                    Customer information
                </h2>
                This is where you can enter your information to receive your burger. 
                <h3>Enter your details:</h3>
                <form>
                    <p>
                        <label for = "fullname">Full name</label><br>
                        <input type = "text" id = "fullname" v-model = "fln" required = "required" placeholder = "First and Last name">
                    </p>
                    <p>
                        <label for = "email">E-mail</label><br>
                        <input type = "email" id = "email" v-model = "em" required = "required" placeholder = "E-mail address">
                    </p>
            
                </form>

                <h3>Please select payment method below:</h3>
                <p>
                    <label for="payment">Payment method</label><br>
                    <select id="payment" v-model = "pay">
                        <option selected = "selected">Swish</option>
                        <option>Credit card</option>
                        <option>PayPal</option>
                        <option>Apple/ Samsung Pay</option>
                    </select>
                </p>
                <h3>Enter your gender below:</h3>
                <p>
                    <label for ="male">Male</label>
                    <input type = "radio" id ="male" value="Male" v-model = "gender">
                </p>
                <p>
                    <label for ="female">Female</label>
                    <input type = "radio" id = "female" value="Female" v-model = "gender">
                </p>
                <p>
                    <label for ="other">Do not wish to disclose</label>
                    <input type = "radio" id = "other" value = "Do not wish to disclose" v-model = "gender">
                </p>

                <span>Any special requests for your order?</span> <br>
                <textarea v-model = "request" placeholder = "None"> </textarea> <br>
                <br>

                <button type = "button" v-on:click = "sendInfo">
                    Place order
                </button>
            <div class = "map-container">
                <div id = "map" v-on:click = "setLocation"> 
                    <div class = "dots" 
                    v-bind:style = "{left: location.x + 'px', top: location.y+'px'}">
                    T             
                    </div>
                </div>
            </div>


            </section>
        </main>

<hr>
        <footer>
            &copy J-Ryde Burgers, all rights reserverd 2026

        </footer>

</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'

const socket = io("localhost:3000");

function MenuItem (itemName, imgURL, kCal, glu, lac, ingredients) {
  this.name = itemName;
  this.imgURL = imgURL;
  this.calories = kCal;
  this.isGluten = glu;
  this.isLactose = lac; 
  this.ingredients = ingredients;
}

const burgerarray = [
  new MenuItem ("The Ultimate Mouth Surprise", "/img/ultimate.png", 5400, true, true, ["Bacon", "Coffee", "Secret sauce", "Cumin"]),
  new MenuItem ("The Baconator (not for weak hearts)", "/img/baconator.jpg", 8200, true, true, ["Bacon", "More Bacon","Bacon sauce", "Facon"]),
  new MenuItem ("The cheesiest cheesy cheese burger of cheese", "/img/cburger.jpg", 4950, true, true, ["Blue cheese", "Cheddar cheese", "Gouda cheese", "Gryere cheese", "Mozzarella cheese", "Parmesan cheese", "Pecorino Romano cheese", "Chévre cheese"])
];


export default {
  name: 'HomeView',
  components: {
    Burger
  },

  data: function () {
    return {
      burgers: menu,
      fln: "",
      em: "",
      pay: "Swish",
      gender: "",
      request: "",
      orderedBurgers: {},
      location:{x:0, y:0}
    }
  },
  
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
   
    setLocation: function (event) {
        var offset = {
            x: event.currentTarget.getBoundingClientRect().left,
            y: event.currentTarget.getBoundingClientRect().top
        };
        this.location = {
            x: event.clientX -10 - offset.x,
            y: event.clientY - 10 - offset.y
        };

},

    sendInfo: function (event) {
        console.log("Name", this.fln);
        console.log("E-mail:", this.em);
        console.log("Payment method:", this.pay);
        console.log("Gender of customer:", this.gender);
        console.log("Speical request:", this.request);
        console.log("Amount of burgers:", this.orderedBurgers);

        socket.emit("addOrder", {
            orderId: this.getOrderNumber(),
            details: {
                x: this.location.x,
                y: this.location.y,
                name: this.fln,
                email: this.em,
                gender: this.gender,
                payment: this.pay,
                request: this.request
            },
            orderItems: this.orderedBurgers
        });
    },
    addToOrder: function (event) {
        if (event.amount > 0){
        this.orderedBurgers[event.name] = event.amount;
        console.log(this.orderedBurgers);
        }
        else {
            delete this.orderedBurgers[event.name]
        }
    }
  }
}

</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Agrave+Pro:wght@100..700&display=swap');

@media screen and (max-width: 800px) {
    h1 {
        font-size: 6vw;
    }
}
.map-container {
    width: 100%;
    height: 1000px;
    overflow: scroll; 
    border: 2px solid black;


}

#map {
    background: url("/img/polacks.jpg");
    height: 1078px;
    width: 1920px;
    position: relative;
    cursor: crosshair;

}

.dots {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width: 20px;
    height: 20px;
    text-align: center;
    line-height: 20px; 
}

body {
    font-size: 15pt;
    font-family: "Agrave Pro", sans-serif; /* everything in body uses this font */
}

#burgers {
    background-color: black;
    color: white;
    padding: 1rem;

}
.burger-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    margin-top: 2rem;
    align-items: stretch; 
}
h2 {
    text-align: center;
}

h3 {
    font-size: 20pt;
    text-align: center;
}

button {
    width: 5rem;
    height: 3rem;
}

button:hover {
    cursor: pointer;
    background-color: greenyellow; 
}

input[type="radio"]:hover, select:hover {
    cursor: pointer;
}

#contact {
    background-color: burlywood;
    color: black;
    padding: 2rem;
    border-top: 4px none black;
    border-bottom: 4px dotted black;
    border-left: 4px dotted black;
    border-right: 4px dotted black;
    text-align: left;
}
#contact h3 {
    text-align: left;
}

p {
    color: rgb(16, 30, 123);
}


h5 {
    font-size: 16pt;
    padding: 0.5rem;
    text-align: center;
}

main, header, footer, nav ul {
    max-width: 120rem;
    margin: 0 auto 0 auto;
}
main {
    background-color: bisque;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
    margin: 0 auto;
    opacity: 0.9;
    height: 400px;
    padding: 0rem;
    position: relative;
    overflow: hidden;
    max-width: 120rem;

}

header img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
}

header h1 {
    width:40rem;
    margin: 0 auto;
    text-align: center;
    font-family: 'Agbalumo';
    font-size: 42pt;
    color: white;
    position: absolute;
    top: 1%;
    left: 25%;
    right: 25%;
    bottom: 25%;
    
    text-shadow: 2px 2px 8px rgb(226, 2, 2);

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
</style>