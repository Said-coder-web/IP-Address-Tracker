<template>
  <main>
    <section class="input p-[20px] h-[300px] relative">
      <h1 class="text-white text-[2rem]">IP Address Tracker</h1>
      <div class="container-input mx-auto mt-[20px] flex max-w-[400px]">
        <input
          v-model="ipOrDomain"
          class="py-[10px] px-[20px] flex-1 outline-none"
          type="text"
          name="text"
          id="text"
          placeholder="Search for any IP address or domain"
        />
        <button
          :class="
            !ipOrDomain
              ? 'bg-[#4e4e4ee3] pointer-events-none transition duration-300'
              : ''
          "
          @click="searchInput(ipOrDomain)"
          class="h-[44px] w-[40px] bg-black text-center cursor-pointer"
        >
          <img
            class="mx-auto"
            src="../assets/images/icon-arrow.svg"
            alt="icon-arrow"
          />
        </button>
      </div>

      <!--=== Result ===-->
      <ul
        :key="requestData['ip address']"
        class="result absolute left-[50%] translate-x-[-50%] bottom-[-75px] max-lg:bottom-[-144.5px] max-sm:bottom-[-129.5px] max-lg:buttom-[-] shadow-md min-h-[150px] bg-white w-[70%] text-left flex min-xl:justify-center items-center max-xl:gap-[15px] max-lg:flex-col font-[700] rounded-xl py-[20px] max-sm:px-[10px] z-[1000]"
      >
        <li
          v-for="(data, i) in requestData"
          :key="i"
          class="md:pl-[30px] md:pr-[80px] max-md:text-center"
        >
          <h2 class="text-[14px] max-sm:text-[12px] opacity-50 uppercase">
            {{ i }}
          </h2>
          <span v-if="i === 'timezone'" class="text-[1.25rem]"
            >UTC {{ data }}</span
          >
          <span v-else class="text-[1.25rem] max-sm:text-[1rem]">{{
            data
          }}</span>
        </li>
      </ul>
    </section>

    <!--=== Map ===-->
    <div id="map"></div>
  </main>
</template>

<script>
import L from "leaflet";
import "leaflet/dist/leaflet.css";

export default {
  data() {
    return {
      map: null,
      marker: null,
      ipOrDomain: "",
      requestData: {
        "ip address": "41.223.240.205",
        location: "Cairo in EG",
        timezone: "+03:00",
        isp: "LINKdotNET",
      },
    };
  },

  methods: {
    async searchInput(ip) {
      if (this.ipOrDomain) {
        const isDomain = isNaN(ip.replace(/\./g, ""));
        const query = isDomain ? `&domain=${ip}` : `&ipAddress=${ip}`;

        await fetch(
          `https://geo.ipify.org/api/v2/country,city,vpn?apiKey=at_GZr7ZABwnKVG3VOp08FzurlmcS8GB${query}`
        )
          .then((res) => res.json())
          .then((data) => {
            this.requestData["ip address"] = data.ip;
            this.requestData["location"] = data.location.city;
            this.requestData["timezone"] = data.location.timezone;
            this.requestData["isp"] = data.isp;

            const lat = data.location.lat;
            const lng = data.location.lng;

            this.map.setView([lat, lng], 12);

            // إزالة الـ marker القديم
            if (this.marker) {
              this.map.removeLayer(this.marker);
            }
            this.marker = L.marker([lat, lng], { animate: false })
              .addTo(this.map)
              .bindPopup(
                `<b style='font-size: 20px;'>${data.location.city}</b> in ${data.location.country}`
              )
              .openPopup();
          })
          .catch(() => {
            this.requestData["ip address"] = "Not found";
            this.requestData["location"] = "Not found";
            this.requestData["timezone"] = "Not found";
            this.requestData["isp"] = "Not found";
          });
      }
    },
  },
  name: "HomePage",
  mounted() {
    // Fix marker icons
    delete L.Icon.Default.prototype._getIconUrl;
    L.Icon.Default.mergeOptions({
      iconUrl: require("../assets/images/icon-location.svg"),
      iconRetinaUrl: require("leaflet/dist/images/marker-icon-2x.png"),
      shadowUrl: require("leaflet/dist/images/marker-shadow.png"),
    });

    // إنشاء الخريطة
    this.map = L.map("map").setView([30.0444, 31.2357], 12);

    // إضافة الـ Tile Layer
    L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
      attribution:
        '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
    }).addTo(this.map);

    // إضافة الـ Marker
    L.marker([30.0444, 31.2357])
      .addTo(this.map)
      .bindPopup("<b style='font-size: 20px;'>Cairo</b> in EG")
      .openPopup();
  },
};
</script>

<style lang="scss">
section.input {
  background: url(../assets/images/pattern-bg-desktop.png);
  background-size: cover;

  @media (max-width: 768px) {
    background: url(../assets/images/pattern-bg-mobile.png);
    background-size: cover;
  }

  .container-input {
    input {
      border-radius: 10px 0 0 10px;
    }
    button {
      border-radius: 0 10px 10px 0;
    }
  }

  ul {
    animation: fadeInUp 0.5s ease;

    li {
      &:not(:last-of-type) {
        @media (min-width: 1100px) {
          border-right: 1px solid #b8b8b8;
        }
      }
    }
  }
}

#map {
  height: calc(100vh - 300px);
}

// Animation
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
}
</style>
