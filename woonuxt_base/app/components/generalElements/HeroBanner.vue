<template>
  <div class="relative mx-auto overflow-hidden landing-wrapper">
    <!-- Secțiunea de sus / Header (opțional activabilă) -->
    <section class="top-overlay">
      <div></div>
      <div class="bottom-right"></div>
      <div class="bottom-left" style="display: none;">
        <div class="author-name">JOHN ALEXANDER</div>
      </div>
    </section>

    <!-- Layout Principal -->
    <section class="landing-main-flex">
      <!-- Talisman / Banda roșie verticală (ascunsă pe mobil) -->
      <div class="talisman">
        <div class="talisman-inner">
          <div class="talisman-text-top">
            BEFORE YOU EMBARK <span class="bars">|||||</span>
          </div>
          <hr class="talisman-hr">
          <div class="talisman-text-bottom">
            <span class="bars">|||||</span> ON A JOURNEY OF
          </div>
        </div>
      </div>

      <!-- Containerul central cu textele REVENGE și Imaginea -->
      <div class="revengecontainer">
        <!-- REVENGE nou adăugat sus -->
        <span class="landingtitlu toprevenge">REVENGE</span>

        <span class="landingtitlu firstrevenge">REVENGE</span>
        <span class="landingtitlu secondrevenge">REVENGE</span>
      
        <!-- Imaginea ta optimizată prin NuxtPicture -->
        <div class="waifu-wrapper">
          <NuxtPicture  
            class="waifu"
            width="1400"
            height="800"
            src="/images/rwaifu44.png"
            alt="Hero image"
            loading="eager"
            preload
            sizes="sm:100vw md:100vw lg:100vw xl:100vw 2xl:1400px"
            :img-attrs="{ class: 'object-cover w-full h-[420px] lg:h-[560px] xl:h-[640px]', fetchpriority: 'high' }" 
          />
        </div>

        <!-- Rândul cu efectul de suprapunere REVENGE (contur + plin) -->
        <span class="uk-inline nomaxwidth thirdrevenge">
          <span class="landingtitlu uk-inline thirdfix">REVENGE</span>
          <span class="landingtitlufill">REVENGE</span>
        </span>
        
        <span class="landingtitlu lastrevenge">REVENGE</span>

        <!-- REVENGE nou adăugat jos -->
        <span class="landingtitlu bottomrevenge">REVENGE</span>
      </div>
    </section>

    <!-- Secțiunea de extensie de jos -->
    <div class="extensie-container">
      <div class="extensie"></div>
    </div>
  </div>
</template>

<style scoped>
/* =========================================
   STILURI GENERALE ȘI RESETĂRI
   ========================================= */
.landing-wrapper {
    background: black;
    color: white;
    font-family: "Open Sans", sans-serif;
    font-weight: 400;
    font-size: 20px;
    letter-spacing: 8px;
    position: relative;
    width: 100%;
}

.top-overlay {
    position: absolute;
    height: 100px;
    width: 100%;
    z-index: 10;
}

.bottom-right {
    position: absolute;
    bottom: 0;
    right: 0;
}

.bottom-left {
    position: absolute;
    bottom: 0;
    left: 0;
}

.author-name {
    margin-left: 7rem;
    padding: 1rem;
    letter-spacing: 4px;
}

.landing-main-flex {
    display: flex;
    width: 100%;
}

.bars {
    letter-spacing: -8px;
}

/* Stiluri de bază pentru textul REVENGE (contur) */
.landingtitlu {
    font-family: "Roboto", sans-serif;
    font-weight: 900;
    font-style: normal;
    letter-spacing: 2px;
    transform: scaleX(1.1);
    word-wrap: unset;
    color: transparent;
    -webkit-text-stroke-width: 1px;
    -webkit-text-stroke-color: white;
    user-select: none;
    text-align: center;
    display: inline-block;
}

/* Textul plin care stă dedesubt/peste în funcție de z-index */
.landingtitlufill {
    font-family: "Roboto", sans-serif;
    font-weight: 900;
    font-style: normal;
    letter-spacing: 2px;
    transform: scaleX(1.1);
    position: absolute;
    color: white;
    left: 0;
    top: 0;
    z-index: 3;
    word-wrap: unset;
    user-select: none;
}

.uk-inline {
    position: relative;
    display: inline-block;
}

.extensie-container {
    position: relative;
}

.extensie {
    width: 100vw;
    height: 20vh;
    background-color: black;
    position: absolute;
    top: -30px;
    left: 0;
}

/* =========================================
   MEDIA QUERY: LANDSCAPE (Desktop/Orizontal)
   ========================================= */
@media (orientation: landscape) {
    .landing-wrapper {
        font-size: 20px;
        letter-spacing: 8px;
    }

    .talisman {
        width: 20%;
        height: 100vh;
        display: flex;
        align-items: flex-end;
        justify-content: flex-end;
        flex-direction: column;
        font-size: 1.13rem;
    }

    .talisman-inner {
        background-color: red;
        width: 12rem;
        height: 100vh;
        margin: auto;
        margin-top: 6rem;
        text-orientation: upright;
        writing-mode: vertical-lr;
        vertical-align: middle;
        border-radius: 4px 4px 0 0;
        border: 1px solid maroon;
        padding-left: 2rem;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
    }

    .talisman-text-top {
        text-align: left;
        padding: 1rem;
        padding-top: 3rem;
    }

    .talisman-text-bottom {
        text-align: right;
        padding: 1rem;
        padding-bottom: 3rem;
    }

    .talisman-hr {
        border: none;
        border-top: 1px solid rgba(255, 255, 255, 0.3);
        margin: 0;
    }

    .landingtitlu {
        font-size: 250px;
        line-height: 220px;
        letter-spacing: 5px;
        transform: scaleX(1.2);
    }

    .landingtitlufill {
        font-size: 250px;
        line-height: 220px;
        letter-spacing: 5px;
        transform: scaleX(1.2);
    }

    .revengecontainer {
        width: 80%;
        display: flex;
        height: 100vh;
        align-items: center;
        justify-content: flex-end;
        flex-direction: column;
        position: relative;
    }

    .waifu-wrapper {
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        z-index: 4;
    }

    .waifu {
        height: 98vh !important;
        width: auto;
    }

    .thirdfix {
        z-index: 5;
    }

    .lastrevenge {
        line-height: 150px;
        padding-top: 50px;
    }

    .toprevenge, .bottomrevenge {
        display: none; /* Ascunse pe landscape, adaptate pentru mobil */
    }
}

/* =========================================
   MEDIA QUERY: PORTRAIT (Mobil/Vertical)
   ========================================= */
@media (orientation: portrait) {
    .landing-wrapper {
        height: 50vh;
        overflow: hidden;
    }

    .talisman {
        display: none;
    }

    /* Am redus dimensiunea folosind VW (viewport width) ca să nu mai iasă din ecran pe telefon */
    .landingtitlu {
        font-size: 20vw;
        line-height: 18vw;
        max-width: unset;
    }

    .landingtitlufill {
        font-size: 20vw;
        line-height: 18vw;
        max-width: unset;
    }

    .revengecontainer {
        width: 100%;
        display: flex;
        height: 55vh;
        align-items: center;
        justify-content: center; /* Centrat mai bine pe mobil */
        flex-direction: column;
        position: relative;
    }

    .waifu-wrapper {
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        z-index: 4;
        max-height: 55vh;
        pointer-events: none;
    }

    .waifu {
        height: auto;
        max-height: 85vh;
        width: auto;
    }

    .nomaxwidth {
        max-width: unset;
    }

    .firstrevenge {
        transform: scaleX(1.1) translateX(5%);
    }

    .secondrevenge {
        transform: scaleX(1.1) translateX(-5%);
    }

    .thirdrevenge {
        position: relative;
    }

    .lastrevenge {
        transform: scaleX(1.1) translateX(4%);
    }

    .thirdfix {
        opacity: 1;
    z-index: +222;
    }

    /* Setări opționale pentru rândurile suplimentare de sus și jos pe mobil */
    .toprevenge {
        transform: scaleX(1.1) translateX(-3%);
    }

    .bottomrevenge {
        transform: scaleX(1.1) translateX(2%);
    }
}
</style>