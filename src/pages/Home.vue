<template>
  <header>
    <nav class="navbar navbar-expand-sm fixed-top mx-auto">
      <div class="container-fluid" >
        <div class="navbar-logo">
          <img :src="'./trippy-logo.png'" alt="Trippy">
          <a href="/">Trippy</a>
        </div>
        <button class="navbar-toggler" type="button" :class="visible ? null : 'collapsed'" data-bs-toggle="collapse"
          data-bs-target="#navContent" aria-controls="navContent" :aria-expanded="visible ? 'true' : 'false'"
          @click="visible = !visible" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navContent">
          <ul class="navbar-nav ms-auto navbar-links">
            <li class="nav-item">
              <a class="nav-link" href="/" @click.prevent="scrollTo('home')">Home</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="scrollTo('about')">About</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="scrollTo('features')">Features</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="scrollTo('reviews')">Partners</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#" @click.prevent="scrollTo('team')">Team</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" @click.prevent="openModal">Contact</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>
  </header>
  <!-- BANNER SECTION -->

<div class="banner-container d-flex align-items-center min-vh-100 min-vw-80 overflow-hidden" data-aos="zoom-in" id="home">
  <div class="container">
    <div class="row align-items-center">
      <div class="col-12 col-md-6 banner-heading text-center text-md-start">
        <h1  class="display-6 fw-medium display-md-2 display-lg-2">Your Trusted Partner <br>in <span style="color: #8aaae5;">Every Trip!</span></h1>
        <p class="lead">A platform that solves all tour related problems being faced by users, tour agencies or individual tour guides comparably!</p>
        <p class="lead">Book Packaged Trips & Custom Trips With One Platform From Verified Tour Agencies.</p>
        <div class="button-main-container d-flex justify-content-center justify-content-md-start">
          <div class="button-container">
            <div class="text-center">
              <img src="/apple-logo.png" alt="Trippy" class="store-image" />
            </div>
            <p class="text-white text-center">App Store</p>
          </div>
          <div class="button-container mx-2">
            <div class="text-center">
              <img src="/playstore.png" alt="Trippy" class="store-image" />
            </div>
            <p class="text-white text-center">Play Store</p>
          </div>
        </div>
      </div>
      <div class="col-12 col-md-5 mt-4 banner-sub-images text-center text-md-start">
        <div class="image-container bucket-image mb-2">
          <img src="/Customizetrip.png" alt="Trippy" class="image img-fluid" />
        </div>
        <div class="image-container home-image mb-2">
          <img src="/Home.png" alt="Trippy" class="image img-fluid" />
        </div>
        <div class="image-container profile-image mb-2">
          <img src="/agent.png" alt="Trippy" class="image img-fluid" />
        </div>
        <div class="image-container itin-image mb-2">
          <img src="/guide.png" alt="Trippy" class="image img-fluid" />
        </div>
      </div>
    </div>
  </div>
</div>

  <!--Section Our Mission-->

  <div class="container-fluid mt-5 mission">
    <div class="col-12 justify-center text-center vertical">
      <p class="display-6 display-sm-4 fw-medium display-md-2 display-lg-2">Making trips Affordable and Accessible for Everyone!
      </p>
    </div>
  </div>

  <!--END Our Mission-->
  <!-- SECTION TWO -->
  <div class="container-fluid mt-5" data-aos="fade-down" id="about">
<div class="container-fluid mt-5" data-aos="fade-down" id="about">
  <div class="row text-center">
    <div class="col-12">
      <h1 class="display-6 fw-medium display-md-2 display-lg-2 ">Why Choose <span style="color: #8aaae5;">Trippy?</span></h1>
    </div>
  </div>
  <div class="row mt-5">
    <div class="col-12 col-md-8 offset-md-2 text-center">
      <p class="px-3 px-md-5">
        Trippy addresses the hassle of searching for trips and packages on social media, where finding all travel
        agencies and comparing their offers is challenging. Social media often lacks reliable reviews and ratings,
        making it hard for users to trust the information. For agencies, finding potential customers on social media
        is equally difficult. Trippy fills this significant market gap by providing a centralized platform where users
        can easily compare prices, read genuine reviews, and book with confidence. For agencies, it offers a direct
        connection to potential customers, streamlining their marketing efforts. Ensuring trust and quality, Trippy is
        the go-to solution for all tourism needs in Pakistan.
      </p>
    </div>
  </div>
  <div class="row mt-5">
    <div class="col-12 col-md-8 offset-md-2 text-center">
      <p class="px-3 px-md-5">
        At Trippy, we're shaking up the travel game with our trio of handy apps designed to make your adventures
        smoother and more enjoyable. Our Agent's App lets travel agents easily handle bookings and offer top-notch
        personalized services. The User's App is your go-to for exploring, planning, and booking trips without any
        hassle. Lastly, our Guide's App is for the agents dedicated guides who accompany travelers on their trips,
        making sure everything goes off without a hitch and adding that extra special touch to your journey. With
        Trippy, you've got the perfect travel buddy right in your pocket. Ready to explore? Let’s go!
      </p>
    </div>
    <div class="col-12 col-md-2 position-relative">
      <img src="/leftbg.png" alt="Trippy" class="img-fluid image-behind-content">
    </div>
  </div>
</div>

  <div class="row mt-5 section-three">
    <div class="col-12 col-md-2 position-relative" > 
      <img src="/rightbg.png" alt="Trippy" class="img-fluid image-behind-content-two">
    </div>
    <div class="col-12 col-md-3 section-two-image d-flex flex-column justify-content-center align-items-center">
      <img src="/agent.png" alt="Trippy">
      <div class="mt-2" id="boundless">
        <h5 class="text-center">Agent's App</h5>
        <small class="text-center">Empower agents with seamless booking management and personalized service tools,
          enhancing customer satisfaction and business efficiency.</small>
      </div>
    </div>
    <div class="col-12 col-md-3 section-two-image d-flex flex-column justify-content-center align-items-center">
      <img src="/Home.png" alt="Trippy" class="img-fluid">
      <div class="mt-2" id="boundless">
        <h5 class="text-center">User's App</h5>
        <small>Effortlessly explore, plan, and book your dream trips with verified agencies for a hassle-free,
          trustworthy travel experience.</small>
      </div>
    </div>
    <div class="col-12 col-md-3 section-two-image d-flex flex-column justify-content-center align-items-center">
      <img src="/guide.png" alt="Trippy">
      <div class="mt-2" id="boundless">
        <h5 class="text-center">Guide's App</h5>
        <small>Dedicated guides accompany travelers, ensuring smooth trips and enriching experiences with local
          expertise and support.</small>
      </div>
    </div>
  </div>
</div>

  <!-- SECTION THREE -->
 <div class="container section-three mt-5" data-aos="flip-left">
  <div class="row">
    <div class="col-12 col-md-6">
      <h2 class="display-6 fw-medium display-md-2 display-lg-2 mt-3">
        Now Users Can Create <br /><span style="color: #8aaae5;">Trips too! </span>Surprised Right?
      </h2>
      <h6>Can’t find the perfect trip package or prefer a personalized adventure? Trippy’s Custom Trip module lets you
        design your dream journey with ease.</h6>
      <p class="mt-3">
        Trippy helps you create a custom trip based on your unique preferences. Simply enter your trip details, such
        as name, travel dates, destinations, number of travelers, and budget. Once submitted, travel agents can view
        your request and send personalized offers. Just like on freelance platforms, you receive multiple proposals,
        compare them, and pick the one that suits you best.
      </p>
      <div class="row mt-5">
        <div class="col-5 col-md-5 order-md-1">
          <img src="/custom1.png" alt="Trippy" class="section-three-image-one img-fluid">
        </div>
        <div class="col-2 col-md-2 order-md-3">
          <img src="/circleone.png" alt="Trippy" class="img-fluid">
        </div>
        <div class="col-5 col-md-5 order-md-4">
          <img src="/custom0.png" alt="Trippy" class="section-three-image-two img-fluid">
        </div>
      </div>
    </div>
    <div class="col-12 col-md-1"></div>
    <div class="col-12 col-md-5">
      <img src="/circleone.png" alt="Trippy" class="section-three-image-four img-fluid">
      <img src="/circleone.png" alt="Trippy" class="section-three-image-five img-fluid">
      <div class="row mt-4">
        <div class="one-container">
          <div class="one">
            <p>1</p>
          </div>
        </div>
        <h5 class="mt-3">Create Your Trip:</h5>
        <p>Customize your trip by specifying details like trip name, travel dates, destinations, number of travelers,
          and budget. Submit your request to get started.</p>
      </div>
      <div class="row mt-2">
        <div class="one-container">
          <div class="one">
            <p>2</p>
          </div>
        </div>
        <h5 class="mt-3">Receive Offers:</h5>
        <p>Travel agents will send you tailored proposals, including additional destinations, adjusted dates, and
          custom pricing. They may even attach photos to give you a better idea of what to expect.</p>
      </div>
      <div class="row mt-2">
        <div class="one-container">
          <div class="one">
            <p>3</p>
          </div>
        </div>
        <h5 class="mt-3">Choose and Book:</h5>
        <p>Review the offers from various agents, compare the options, and select the one that fits your needs. Accept
          the offer, proceed with payment, and get ready for an unforgettable journey!</p>
      </div>
    </div>
  </div>
</div>


  <!-- SECTION FOUR -->
  <div class="container mt-5" data-aos="zoom-in-down" id="features">
  <div class="row justify-content-center align-items-center">
    <div class="col-12 text-center">
      <h1 class="display-6 fw-medium display-md-2 display-lg-2 mt-3">Pakistan's Premier Travel and Tourism Agency Platform!</h1>
    </div>
  </div>
  <div class="row mt-5">
    <div class="col-12 col-md-4 section-four  mb-4 mb-md-0">
      <img src="/verifiedagency.png" alt="Trippy" class="img-fluid">
      <h5>Verified Agencies</h5>
      <p>Book with confidence through our network of verified travel agencies, ensuring a trustworthy and seamless travel experience every time.</p>
    </div>
    <div class="col-12 col-md-4 section-four mb-4 mb-md-0">
      <img src="/seamlessbooking.png" alt="Trippy" class="img-fluid">
      <h5>Seamless Booking</h5>
      <p>Easily explore, plan, and book your trips through our user-friendly app, designed to make the entire process smooth and stress-free.</p>
    </div>
    <div class="col-12 col-md-4 section-four mb-4 mb-md-0">
      <img src="/Customersupport.png" alt="Trippy" class="img-fluid">
      <h5>Real-Time Support</h5>
      <p>Get assistance whenever you need it with our 24/7 customer support, ensuring your trip goes off without a hitch.</p>
    </div>
  </div>
  <div class="row mt-5">
    <div class="col-12 col-md-4 section-four mb-4 mb-md-0">
      <img src="/Booking.png" alt="Trippy" class="img-fluid">
      <h5>Exclusive Deals</h5>
      <p>Access special discounts and exclusive offers on trips, making your dream vacation both affordable and unforgettable.</p>
    </div>
    <div class="col-12 col-md-4 section-four mb-4 mb-md-0">
      <img src="/customtrip.png" alt="Trippy" class="img-fluid">
      <h5>Custom Trips</h5>
      <p>Design your own trip by specifying details like destinations, dates, and budget. Receive personalized offers from verified travel agents.</p>
    </div>
    <div class="col-12 col-md-4 section-four mb-4 mb-md-0">
      <img src="/integratedpayment.png" alt="Trippy" class="img-fluid">
      <h5>Integrated Payments</h5>
      <p>Pay effortlessly within the app, including options like "Trip Now, Pay Later," to make financing your trip more convenient.</p>
    </div>
  </div>
</div>

  <!-- SECTION FIVE -->
  <div class="container mt-5" data-aos="fade-out" id="reviews">
    <div class="row">
      <div class="col-12 text-center mb-5">
        <h1 class="display-6 fw-medium display-md-2 display-lg-2">Our Partners</h1>
      </div>
    </div>
    <div class="row">
      <div class="carousel">
        <transition name="slide" mode="out-in">
          <div class="slide" :key="currentIndex">
            <div class="col-4 customer-container" v-for="(customer, i) in slides[currentIndex]" :key="i">
              <img :src="customer.image" alt="Trippy">
              <div class="d-flex flex-row agency-name-container">
                <h6>{{ customer.name }}</h6>
              </div>


            </div>
          </div>
        </transition>
      </div>
    </div>
  </div>
  <!-- SECTION OUR TEAM -->
  <div class="container" style="margin-bottom: 120px; " id="team" data-aos="zoom-in">
     <div class="col-12 text-center" style="padding-top: 90px;" id>
        <h1 class="display-6 fw-medium display-md-2 display-lg-2">Our Team</h1>
      </div>
    <div class="row">
      <div class="col-12">
        <div class="teamGrid">
        
         
          <div class="colmun">
            <div class="teamcol">
              <div class="teamcolinner">
                <div class="avatar"><img src="/syedasunaina.jfif" alt="Syeda Sunaina"></div>
                <div class="member-name">
                  <h5 class="text-center">Syeda Sunaina</h5>
                  <h6 class="text-center">Product Designer & Co Founder</h6>
                </div>
                <div class="member-info">
                  <p class="text-center">UI/UX Design for all apps and websites, coordination with Frontend and
                    Full Stack Developers</p>
                </div>
                <div class="member-mail">
                  <p class="text-center"> <a href="https://www.linkedin.com/in/sunainacodes/" target="_blank"><img
                        src="/linkedin1.png" alt="Syeda Sunaina" style="width: 30px; height: 30px;"></a> </p>
                </div>
              </div>
            </div>
          </div>
           <div class="teamcol">
              <div class="teamcolinner">
                <div class="avatar"><img src="/ayeshaafzal.jpeg" alt="Ayesha Afzal"></div>
                <div class="member-name">
                  <h5 class="text-center">Ayesha Afzal</h5>
                  <h6 class="text-center">Frontend Developer</h6>
                </div>
                <div class="member-info">
                  <p class="text-center">Converts UI/UX designs into frontend code for websites, mobile apps,
                    and web apps</p>
                </div>
                <div class="member-mail">
                  <p class="text-center"> <a href="https://www.linkedin.com/in/ayeshaafzalqadir/" target="_blank"><img
                        src="/linkedin1.png" alt="Ayesha Afzal" style="width: 30px; height: 30px;"></a> </p>
                </div>
              </div>
            </div>
        </div>
      

      </div>
    </div>
  </div>

  <!-- SECTION SIX -->
  <div class="last-banner-container mt-5  d-flex align-items-center min-vh-100 min-vw-80" data-aos="zoom-down">
    <div class="container">
      <div class="row align-items-center">
        <div class="col-md-6 order-md-2 last-banner-heading">
          <div class="navbar-logo-last">
            <!--<a href="/">Trippy</a>-->
            <a href="#"><img src="/trippy-logo.png" alt="Trippy" /></a>
            <h2 style="margin-top: 27px;">&nbsp;<img src="/infinity.png" alt="Trippy"
                style="width: 30px; height: 30px;" />&nbsp;</h2>
            <a href="https://intagnity.com" target="_blank"><img src="/intagnity.webp" alt="Intagnity Ventures" /></a>
            <!--<a href="https://intagnity.com" target="_blank">Intagnity Ventures</a>-->
          </div>
          <h1 class="display-6 fw-medium display-md-2 display-lg-2">Who is Behind <span
              style="color: #8aaae5;">Trippy?</span></h1>
          <p class="lead">
            Trippy is a product of <b>Intagnity Ventures (Private) Limited</b>, dedicated to transforming the travel
            experience through cutting-edge innovation and technology. Our mission is to make tourism affordable and
            accessible for everyone, and to bridge the gap between travelers and travel agencies, providing a seamless,
            transparent, and trustworthy platform. With features like custom trip creation, real-time support, verified
            agencies, and integrated payment options, Trippy ensures every journey is personalized and hassle-free.
          </p>
          <div class="last-button-main-container d-flex justify-content-center">
            <div class="last-button-container mx-2">
              <div class="text-center justify-center align-center">
                <img src="/apple-logo.png" alt="Trippy" class="store-image" />
              </div>
              <p class="ms-2 mx-2 text-white text-center">App Store</p>
            </div>
            <div class="last-button-container mx-2">
              <div class="text-center justify-center align-center">
                <img src="/playstore.png" alt="Trippy" class="store-image" />
              </div>
              <p class="ms-2 mx-2 text-white text-center">Play Store</p>
            </div>
          </div>
        </div>
        <div class="col-md-6 order-md-1 last-banner-sub-images">
          <div class="image-container bucket-image">
            <img src="/Customizetrip.png" alt="Trippy" class="image" />
          </div>
          <div class="image-container home-image">
            <img src="/Home.png" alt="Trippy" class="image" />
          </div>
          <div class="image-container profile-image">
            <img src="/agent.png" alt="Trippy" class="image" />
          </div>
          <div class="image-container itin-image">
            <img src="/guide.png" alt="Trippy" class="image" />
          </div>
        </div>
      </div>
    </div>


  </div>
<!-- FOOTER -->
<div class="container-fluid footer-section py-5">
  <div class="container">
    <div class="row gy-4 align-items-start">

      <!-- Logo -->
      <div class="col-12 col-md-4 text-center text-md-start">
        <div class="navbar-logo d-flex align-items-center justify-content-center justify-content-md-start gap-2">
          <img
            :src="'./trippy-logo.png'"
            alt="Trippy"
            class="img-fluid"
            style="max-height: 50px;"
          />

          <a
            href="/"
            class="text-decoration-none fw-bold m-0"
            style="font-size: 20px;"
          >
            Trippy
          </a>
        </div>

        <p class="mt-3 mb-0">
          Explore Pakistan with comfort, trust, and adventure.
        </p>
      </div>

      <!-- Links -->
      <div class="col-12 col-md-4 text-center text-md-start">
        <h6 class="mb-3 fw-bold">Quick Links</h6>

        <ul class="list-unstyled mb-0">
          <li class="mb-2"><a href="#">Home</a></li>
          <li class="mb-2"><a href="#">About</a></li>
          <li class="mb-2"><a href="#">Features</a></li>
        </ul>
      </div>

      <!-- Contact -->
      <div class="col-12 col-md-4 text-center text-md-start">
        <h6 class="mb-3 fw-bold">Connect with us</h6>

        <div class="d-flex align-items-center justify-content-center justify-content-md-start mb-3 gap-2">
          <img
            src="/message.png"
            alt="Email"
            style="width: 22px; height: 22px;"
          />

          <a
            href="mailto:hello@trippy.pk"
            class="text-decoration-none text-white"
          >
            hello@trippy.pk
          </a>
        </div>

        <div class="d-flex justify-content-center justify-content-md-start gap-2">
          <a href="#" class="social-icon">
            <img src="/facebook.png" alt="Facebook" />
          </a>

          <a
            href="https://www.instagram.com/trippy_pk"
            class="social-icon"
            target="_blank"
          >
            <img src="/instagram.png" alt="Instagram" />
          </a>

          <a
            href="https://www.linkedin.com/company/trippypk/"
            class="social-icon"
            target="_blank"
          >
            <img src="/linkedin.png" alt="LinkedIn" />
          </a>
        </div>
      </div>

    </div>

    <p class="text-center mt-5 mb-2">Made with ❤️ in Pakistan</p>

    <hr />

    <p class="text-center mb-0">
      © Copyright 2026 |
      <a
        href="https://intagnity.com"
        target="_blank"
        class="fw-bold text-decoration-none"
        style="color: black;"
      >
        Intagnity Ventures
      </a>
    </p>
  </div>
</div>

  <!--Contact Modal -->
  <div class="modal" id="contactModal" tabindex="-1" aria-labelledby="contactModalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-lg">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Get in touch with Trippy</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"
            @click="closeModal"></button>
        </div>
        <div class="modal-body">
          <!-- Contact Form and Image -->
          <div class="container" data-aos="fade-left">
            <div class="row">
              <div class="col-12 col-md-7">
                <!-- Contact Form -->
                <div class="input-main-container mt-2">
                  <label for="name">Name:</label>
                  <input type="text" class="form-control">
                </div>
                <div class="input-main-container mt-4">
                  <label for="email">Email:</label>
                  <input type="email" class="form-control">
                </div>
                <div class="input-main-container mt-4">
                  <label for="mobile">Mobile No:</label>
                  <input type="tel" class="form-control">
                </div>
                <div class="input-main-container mt-4">
                  <label for="message">Message:</label>
                  <textarea class="form-control" rows="4"></textarea>
                </div>
                <div class="input-main-container mt-4">
                  <button class="custom-btn btn-3">Submit</button>
                </div>
              </div>
              <div class="col-12 col-md-5 mt-5 text-center">
                <img src="/contactus.png" alt="Contact Us" class="img-fluid">
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

</template>

<script>
import { defineComponent, ref, onMounted } from "vue";

export default defineComponent({
  name: "Home",
 
  
  setup() {
    const currentIndex = ref(0);
    const slides = [
      [
        {
          name: "One Day Pilot",
          image: "/onedaypilot.png",
          testimonial: "To promote General Aviation in Pakistan, we started 1-Day Pilot Program, now any one can become Pilot.",
          rating: 5,
        },
        {
          name: "Roadtrip.pk",
          image: "/roadtrip.jpeg",
          testimonial: "At Roadtrips.pk we are providing Executive Class Adventure, Traveling and Event Management Services.",
          rating: 4,
        },
        {
          name: "Tournado",
          image: "/tournado.jpeg",
          testimonial: "The journey of a thousand miles begins with a single step.",
          rating: 5,
        },
      ],
    ];
    let intervalId = null;
    const nextSlide = () => {
      currentIndex.value = (currentIndex.value + 1) % slides.length;
    };
    const startAutoSlide = () => {
      intervalId = setInterval(nextSlide, 3000);
    };
    const stopAutoSlide = () => {
      clearInterval(intervalId);
    };
    onMounted(() => {
      startAutoSlide();
    });
    const visible = ref(false);

    const scrollTo = (id) => {
      const element = document.getElementById(id);
      if (element) {
        element.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    };

    const currentYear = ref(null);
    onMounted(() => {
      currentYear.value = new Date().getFullYear();
    });

    const openModal = () => {
      $('#contactModal').modal('show');
    };

    const closeModal = () => {
      $('#contactModal').modal('hide');
    };
 

    return {
      currentIndex,
      slides,
      nextSlide,
      startAutoSlide,
      stopAutoSlide,
      visible,
      scrollTo,
      openModal,
      closeModal,
      
      currentYear
    };
  },
});
</script>



<style>
@import url("https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");

.section-three {
  margin-top: 100px !important;
}

.position-relative {
  position: relative;
}

.image-behind-content{
  position: absolute;
  top: -80%;
  left: -20;
  height: 100vh;
  width: auto;
  z-index: -1;
}
.image-behind-content-two{
  position: absolute;
  top: -80%;
  right: 0;
  height: 100vh;
  width: auto;
  z-index: -1;
}

* {
  margin-top: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;

}

html {
  scroll-padding-top: 170px;
}

.modal-body {
  max-height: 80vh;
  overflow-y: auto;
}

*::-webkit-scrollbar {
  width: 10px;
}

*::-webkit-scrollbar-thumb {
  background-color: #8aaae5;
  border-radius: 10px;
}

*::-webkit-scrollbar-track {
  background: #eef4f6;
}

.navbar {
  width: 80%;
  background-color: white;
  border-radius: 20px;
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: background-color 0.3s, box-shadow 0.3s, top 0.3s;
  position: fixed;
  top: 0;
  z-index: 1000;
}


header {
  display: flex;
  justify-content: center;
  width: 100%;
  z-index: 1000;
}

.navbar-logo {
  display: flex;
  align-items: center;
}


.navbar-logo img {
  height: 60px;
  width: 70px;
  margin-right: 10px;
}

.navbar-logo a {
  color: #8aaae5;
  font-weight: 700;
  text-decoration: none;
}

.navbar-toggler {
  border: none;
  background: none;
}

.navbar-links {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
}

.navbar-links li {
  margin: 0 15px;
}

.navbar-links a {
  color: black;
  font-weight: 500;
  text-decoration: none;
  position: relative;
  padding: 5px 0;
  transition: color 0.3s;
}

.navbar-links a:hover {
  color: #8aaae5;
}

.navbar-links a:before {
  content: "";
  position: absolute;
  width: 0%;
  height: 2px;
  bottom: 0;
  left: 0;
  background-color: #8aaae5;
  visibility: hidden;
  transition: all 0.3s ease-in-out;
}

.navbar-links a:hover:before {
  visibility: visible;
  width: 100%;
}

.navbar-toggler-icon {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 30 30'%3E%3Cpath stroke='%238aaae5' stroke-linecap='round' stroke-miterlimit='10' stroke-width='2' d='M4 7h22M4 15h22M4 23h22'/%3E%3C/svg%3E");
}


/* BANNER SECTION*/
.banner-container {
  width: 100%;
  margin-top: 80px;
  background-image: url("/bannerbg.svg");
  background-size: cover;
  background-repeat: no-repeat;
  background-attachment: fixed;
}

.button-main-container {
  display: flex;
  flex-direction: row;


}

.button-container {
  display: flex;
  align-items: center;
  background-color: black;
  width: 180px;
  border-radius: 15px;
  justify-content: center;
  /* margin: 0 10px 0 0; */
  transition: all 0.3s ease-in-out;
}

.button-container:hover {
  transform: scale(1.05);
  background-image: linear-gradient(to right, #8aaae5, #000);
  cursor: pointer
}

.agency-name-container {
  display: flex;
  align-items: center;
  margin-top: 10px;
}

.agency-image {
  width: 50px;
  height: 50px;
  margin-right: 10px;
  object-fit: cover;
  border-radius: 100%;
}

.banner-heading {
  padding: 10px;
}

.banner-heading p {
  margin-top: 20px;
  text-align: left;
}

.banner-sub-images {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  margin-left: 7%;
}

.image-container {
  width: 30%;
  margin: 0 auto;
  position: relative;
}


.image {
  width: 100%;
  height: auto;
  display: block;
  animation: mover 1s infinite alternate;

  border-radius: 3%;
  object-fit: cover;
}

.bucket-image,
.profile-image {
  margin-top: 20%;
}

.itin-image {
  margin-top: -10%;
}


.left-bg {
  width: 100%;
  background-image: url("/leftbg.svg");
  background-size: cover;
  height: 90vh;
  left: 200px;

  transform: rotate(360deg);
  position: absolute;

}

.mission {
  background-image: url("/back.jpg");
  min-height: 250px;
  background-attachment: fixed;
  background-repeat:no-repeat;
  margin-top: 0px !important;
  background-size: cover;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}
.mission h1{
  font-size: 48px;
}

.section-two-image {
  background-color: transparent;
 
}

.section-two-image img {
  width: 80%;
  height: auto;
  animation: mover 1s infinite alternate;
  object-fit: contain;
  margin-top: 40px;
  object-position: center;
}


  .section-three-image-two {
    margin-top: 50%
  }

.section-three-image-one,
.section-three-image-two {
  width: 100%;
  height: auto;
  animation: mover 1s infinite alternate;
  object-fit: contain;
  object-position: center;
}

.section-three-image-four {
  position: absolute;
  width: 200px;
  height: 200px;
  left: 50%;
  margin-top: 45%;
  z-index: -1;
}

.section-three-image-five {
  position: absolute;
  width: 200px;
  height: 200px;
  right: 10%;
  margin-top: 5%;
  z-index: -1;
}

.one-container {
  width: 14%;
}

.one {
  background-color: #8aaae5;
  padding: 3px;
  text-align: center;
  height: 40px;
}

.one p {
  font-family: 'Poppins';
  font-weight: 600;
  font-size: 20px;
}

/* SECTION FOUR */
.section-four {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  padding: 10px;
  height: 100%;
}

.section-four img {
  width: 70px;
  height: 70px;
}

.section-four p {
  text-align: justify;
  margin-top: 10px;
}

.customer-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  text-align: center;

}

.customer-container img {
  width: 100%;
  height: 120px;
  border-radius: 100%;
  box-shadow: #8aaae5 1px 2px 3px;
  object-fit: cover;

}

.rating-icon-container img {
  width: 10px;
  height: 10px;
  margin: 1px;
}

.agency-name-container {
  display: flex;
  align-items: center;
  margin-top: 10px;

}

.agency-image {
  width: 40px;
  height: 40px;
  margin-right: 10px;
  object-fit: cover;
}

.slide-enter-active,
.slide-leave-active {
  transition: transform 0.5s ease-in-out;
}

.slide-enter,
.slide-leave-to {
  transform: translateX(-100%);
}

.carousel {
  display: flex;
  justify-content: center;
  align-items: center;
}

.slide {
  display: flex;
}

/* LAST SECTION */
.last-banner-container {
  width: 100%;
  background-image: url("/lastbanner.png");
  background-size: cover;
  background-repeat: no-repeat;
}

.last-banner-heading {

  padding: 10px;
}

.last-banner-sub-images {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  margin-left: 0%;
}

.last-banner-heading h1 {
  text-align: center;
}

.last-banner-heading p {
  margin-top: 20px;
  text-align: center;
}

.last-button-main-container {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: row;
}

.last-button-container {
  display: flex;
  align-items: center;
  background-color: black;
  width: 180px;
  border-radius: 15px;
  justify-content: center;
  margin: 0 10px 0 0;
  transition: all 0.3s ease-in-out;
}

.last-button-container:hover {
  transform: scale(1.05);
  cursor: pointer;
  background-image: linear-gradient(to right, #8aaae5, #000);
}



.store-image {
  height: 30px;
  width: 30px;
}

.navbar-logo-last {
  margin-bottom: 20px;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
}

.navbar-logo-last a {
  align-items: center;
  margin-top: 20px;
  color: black;
  font-weight: 700;
  font-family: "Poppins";
  text-decoration: none;
}

.navbar-logo-last img {
  height: 65px;
  width: 70px;
}

.footer-section {
  background: linear-gradient(to left, #8aaae5, #fff);
}




.footer-section ul li a {
  color: black;
  text-decoration: none;
}

.footer-section ul li a:hover {
  color: #fff;
  text-decoration: none;
}

.social-icon img {
  width: 30px;
  height: 30px;
  transition: transform 0.3s ease;
}

.social-icon img:hover {
  transform: translateY(-5px);
}

.social-icon {
  margin-left: 10px;
}

/* MODAL */

.modal-header {
  border-bottom: #8aaae5 1px solid;
}

.modal-title {
  color: #8aaae5;
  margin-left: 10px;
}

.contact-us-vector img {
  width: 400px;
}

.btn-close {
  color: black;
  background-color: #8aaae5;
  border-radius: 20px;
}



.input-main-container {
  display: flex;
  flex-direction: column;
}

.input-main-container label {
  font-size: 16px;
  font-weight: 500;
}

.input-main-container input {
  border: none;
  border-bottom: 1px solid black;
  margin-top: 10px;
  padding: 5px 0;
  transition: border-color 0.3s, box-shadow 0.3s;
}

.input-main-container input:focus,
.input-main-container input:active {
  border-bottom: 2px solid #8aaae5;
  outline: none;
  box-shadow: 0 2px 5px rgba(138, 170, 229, 0.3);
}

.custom-btn {

  color: #fff;
  border-radius: 5px;
  padding: 10px 25px;
  font-family: 'Lato', sans-serif;
  font-weight: 500;
  background: transparent;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  display: inline-block;
  box-shadow: inset 2px 2px 2px 0px rgba(255, 255, 255, .5),
    7px 7px 20px 0px rgba(0, 0, 0, .1),
    4px 4px 5px 0px rgba(0, 0, 0, .1);
  outline: none;
}

.btn-3 {
  background: #8aaae5;

  line-height: 42px;
  padding: 0;
  border: none;

}

.btn-3 span {
  position: relative;
  display: block;
  width: 100%;
  height: 100%;
}

.btn-3:before,
.btn-3:after {
  position: absolute;
  content: "";
  right: 0;
  top: 0;
  background: #8aaae5;
  transition: all 0.3s ease;
}

.btn-3:before {
  height: 0%;
  width: 2px;
}

.btn-3:after {
  width: 0%;
  height: 2px;
}

.btn-3:hover {

  background: linear-gradient(0deg, #8aaae5 50%, #eef4f6 100%);
  box-shadow: none;
  color: #fff;
}

.btn-3:hover:before {
  height: 100%;
}

.btn-3:hover:after {
  width: 100%;
}

.btn-3 span:before {
  width: 2px;
  height: 0%;
}

.btn-3 span:after {
  width: 0%;
  height: 2px;
}

.btn-3 span:hover:before {
  height: 100%;
}

.btn-3 span:hover:after {
  width: 100%;
}

@keyframes mover {
  0% {
    transform: translateY(0);
  }

  100% {
    transform: translateY(-20px);
  }
}

@media only screen and (max-width: 768px) {
.section-three-image-one,
.section-three-image-two {
  height:70%;
  width: 100%;
 
}
  .lead {
      text-align: center !important; 
    }

.section-two-image img {
  width: 60%;
 
}
  .customer-container img {
    width: 100%;
    height: 100px;
    border-radius: 100%;


  }

  .banner-sub-images {
    position: relative;
    right: 7% !important;
  }

  .footer-section h5 {
    text-align: center !important;
  }

.image-behind-content {
 display: none;
}
.image-behind-content-two {
 display: none;
}




  .section-three-image-four {
    position: absolute;
    width: 100px;
    height: 100px;
    left: 20%;
    margin-top: 45%;
    z-index: -1;
  }

  .section-three-image-five {
    position: absolute;
    width: 100px;
    height: 100px;
    right: 10%;
    margin-top: 5%;
    z-index: -1;
  }

  .one-container {
    width: 14%;
  }

  .one {
    background-color: #8aaae5;
    padding: 3px;
    text-align: center;
    height: 40px;
    width: 40px;
  }
  .banner-heading h1,
 #about h1,
 #team h1,
 #reviews h1,
 #features h1,
 #partners h1,
 .mission p
 {
    font-size: 22px;

  }


  .banner-heading p {
    font-size: 14px;

  }


  .one p {
    font-family: 'Poppins';
    font-weight: 600;
    font-size: 20px;
  }

  .last-banner-sub-images {

    margin-left: 0%;
    margin-top: 80px;
  }

  .last-banner-heading h1 {
    font-size: 20px;

  }

  .last-banner-heading p {
    font-size: 14px;

  }

  .email-container a {
    font-size: 1px;

  }


  .member-mail {
    top: 70% !important;
  }

  .teamGrid {
    grid-template-columns: 1fr !important;
    padding: 0 10px;
    margin-top: 30px !important
  }

  .teamGrid-center {
    grid-template-columns: 1fr !important;
    padding: 0 10px !important;
  }

  .teamGrid-center:nth-child(2) {
    margin-top: 30px !important;
  }

  .teamcol {
    margin-top: 75px
  }
}

/* MEDIA QUERY FOR MOBILE DEVICES END */

.teamGrid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5%;
  margin-top: 100px;
}

.teamGrid-center {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5%;
  padding: 0 200px;
}

.avatar {
  position: absolute;
  left: 0;
  right: 0;
  top: -80px;
  text-align: center;
}

.member-mail {

  position: absolute;
  left: 0;
  right: 0;
  top: 78%;
}

.teamcolinner {
  position: relative;

}

.avatar>img {
  width: 100px;
  margin: auto;
  border-radius: 50%;
  border: 1px solid rgb(170 170 173/ 1);
  box-shadow: 0px 3px 10px 3px rgb(170 170 173 / 0.5);
}

.teamcolinner {
  position: relative;
  border: 1px dashed #ddd;
  min-height: 250px;
  background: #fff;
  z-index: 9;
}

.teamcol {
  padding: 10px;

  background: #fff;
  border-radius: 10px;
  position: relative;
  transition: transform 1s ease-in-out;
}

.teamcol:hover {
  transform: translateY(-30px);
  box-shadow: 0px 3px 10px 3px rgb(170 170 173 / 0.5);
  transition: transform 1s ease-in-out;
}

.teamcol:before {
  content: "";
  width: 50%;
  height: 50%;
  position: absolute;
  right: 0;
  top: 0;
  background: -webkit-linear-gradient(#8aaae5, #eef4f6);
  border-top-right-radius: 10px;
  transition: width 1s ease-in-out;
}

.teamcol:after {
  content: "";
  width: 50%;
  height: 50%;
  position: absolute;
  left: 0;
  bottom: 0;
  background: -webkit-linear-gradient(#8aaae5, #eef4f6);
  border-bottom-left-radius: 10px;
  transition: width 1s ease-in-out;
}

.teamcol:hover::before,
.teamcol:hover::after {
  width: 100%;
  transition: width 1s ease-in-out;
}

.member-name {
  margin-top: 40px;
}

.member-info {
  text-align: center;
  padding: 10px;
  font-size: 14px;
}
</style>
