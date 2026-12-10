<template>
  <div class="album-list">
    <div class="main-title">TOP 50 ALBUMS OF 2026</div>
    <div>
      <div
        v-for="(album, index) in paginatedAlbums"
        :key="index"
        class="album-entry"
      >
        <div class="rank-title-artist">
          <div class="ranking">{{ album.rank }}</div>
          <div class="title-artist">
            <div class="title">{{ album.title }}</div>
            <div class="artist">{{ album.artist }}</div>
            <div class="genre">{{ album.genre }}</div>
          </div>
        </div>
        <div class="album-content">
          <img :src="album.cover" alt="Album Cover" class="album-cover" />
          <div class="album-details">
            <div class="desc">{{ album.desc }}</div>
            <!-- <div class="music-for">
              <span style="font-weight: 700">SOUNDS LIKE: </span
              >{{ album.soundsLike }}
            </div> -->
          </div>
        </div>
        <div v-if="album.videoId" class="video-wrapper">
          <iframe
            :src="'https://www.youtube.com/embed/' + album.videoId"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
            class="video-embed"
          ></iframe>
        </div>
        <div class="divide"></div>
      </div>
    </div>
    <div class="pagination">
      <button @click="prevPage" :disabled="currentPage === 1">Previous</button>
      <button
        v-for="page in totalPages"
        :key="page"
        @click="goToPage(page)"
        :class="{ active: page === currentPage }"
      >
        {{ page }}
      </button>
      <button @click="nextPage" :disabled="currentPage === totalPages">
        Next
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "AlbumList",
  data() {
    return {
      albums: 
      [
  {
    "rank": 50,
    "artist": "Stuck",
    "title": "Optimizer",
    "cover": "./albums2026/50.jpg",
    "videoId": "PaCC2WL41I4",
    "genre": "Post Punk",
    "desc": "We could talk forever about the Indie Landfill re: bands like The Kooks, The Fratellis, The Wombats, and Maxïmo Park, all tossed into that thick, wired bargain bin inside a Media Play in 2005, selling for three bucks. But there isn’t nearly as much conversation around the same concept applied to post punk. That’s beside the point, though. What matters is that Stuck stands out from what I’m going to coin the Post Punk Worm Bin."
  },
  {
    "rank": 49,
    "artist": "Hammok",
    "title": "When Does This Place Become Our Scene",
    "cover": "./albums2026/49.jpg",
    "videoId": "Ax7gd2NMWQM",
    "genre": "Post-Hardcore, Noise Rock",
    "desc": "Why yes, I am angry and I DO like Knocked Loose. How did you know?"
  },
  {
    "rank": 48,
    "artist": "mary in the junkyard",
    "title": "Role Model Hermit",
    "cover": "./albums2026/48.jpg",
    "videoId": "k_bZX1E-yqI",
    "genre": "Art Rock",
    "desc": "The same could be said for this Post Brexit Punk lineup of bands coming out of Where-evercheshire, EU-KAY but Mary in the Junkyard (still not sold on the band name) wrote a really good album that has a 10 outta 10 song (New Muscles) that will make you say \"how has this not been a song yet, innit mate?!\" or whatever."
  },
  {
    "rank": 47,
    "artist": "Curió Curió",
    "title": "Curió Curió",
    "cover": "./albums2026/47.jpg",
    "videoId": "kc0WGQoWloY",
    "genre": "Música Popular Brasileira",
    "desc": "Uau, que álbum divertido! Estou dançando e dançando, girando e girando feito um pião. Na voz do Borat Muito bom!"
  },
  {
    "rank": 46,
    "artist": "Sideshow",
    "title": "TIGRAY FUNK",
    "cover": "./albums2026/46.jpg",
    "videoId": "jGxI99-CPDE",
    "genre": "Hip Hop",
    "desc": "Computer: please upload image.JPEGMAFIA and iterate over and over until its a shell of its former self? I think not. Mainstream Hip Hop may be far from its highpoint but April showers will being May flowers"
  },
  {
    "rank": 45,
    "artist": "The Lemon Twigs",
    "title": "Look for Your Mind!",
    "cover": "./albums2026/45.jpg",
    "videoId": "KebkA9IVos4",
    "genre": "Power Pop",
    "desc": "GARAGE SALE: Red Kross Rd. Everything must go, including infectious Power Pop grooves, slightly psychdelic tea cups, secretly brainy lyrics that smell like a garage."
  },
  {
    "rank": 44,
    "artist": "Death Cab for Cutie",
    "title": "I Built You a Tower",
    "cover": "./albums2026/44.jpg",
    "videoId": "qdG-kUW5ZjM",
    "genre": "Indie Rock",
    "desc": "Ben Gibbard’s best days are spent as a sleeper agent, lying dormant behind a Best Buy in 2003. The moment someone utters words like “Teeth,” “Bones,” or “Coastline,” he awakens, guitar in hand, sporting a haircut that screams, “The early 2000s never died. Now, where’s my Garden State DVD?”"
  },
  {
    "rank": 43,
    "artist": "Frog",
    "title": "Frog For Sale",
    "cover": "./albums2026/43.jpg",
    "videoId": "4JYtaB1920g",
    "genre": "Bedroom Pop, Indie Pop",
    "desc": "If They Might Be Giants made being nerdy and silly palatable to a modern audience, then Frog made being silly and just a little dork-pilled cool again—at least cool enough to keep putting out great records. Bonus points: When you Google their band name, you’ll never believe what kind of animal sometimes shows up."
  },
  {
    "rank": 42,
    "artist": "Cletus Strap",
    "title": "rappers suck.",
    "cover": "./albums2026/42.jpg",
    "videoId": "0oBKiBzQZLk",
    "genre": "Hip Hop",
    "desc": "I disagree. Rappers do not suck. Some do, I am sure. But Cletus Strap, for instance, does not suck. Actually, I think he is pretty fweaking EPIC, you guys."
  },
  {
    "rank": 41,
    "artist": "The Blood Mountain Black Metal Choir",
    "title": "Songs From a Dying Empire",
    "cover": "./albums2026/41.jpg",
    "videoId": "BwJSGKTqTxU",
    "genre": "Black Metal, Blackgaze",
    "desc": "\"Mind you, sometimes the angels smoke, hiding it with their sleeves, and when the archangel comes, they throw the cigarettes away: that's when you get shooting stars.\""
  },
  {
    "rank": 40,
    "artist": "Swapmeet",
    "title": "Mount Zero",
    "cover": "./albums2026/40.jpg",
    "videoId": "3039fwj-OUo",
    "genre": "Slacker Rock",
    "desc": "Here is my hot take that very well may get me arrested by every 50 something dirtbag: Sonic Nurse is Sonic Youths best album and it's not even close. Actually, it is because they also wrote Dirty and Goo and Sister and Washing Machine but the hyperbole makes this work. Anyway, welcome back, Late Period Sonic Youth."
  },
  {
    "rank": 39,
    "artist": "Threat Modeling",
    "title": "Threat Modeling",
    "cover": "./albums2026/39.jpg",
    "videoId": "0sLdUY4Lw6Q",
    "genre": "Powerviolence",
    "desc": "What if a sentence could measure the length of an album"
  },
  {
    "rank": 38,
    "artist": "Joyce Manor",
    "title": "I Used to Go to This Bar",
    "cover": "./albums2026/38.jpg",
    "videoId": "IHwfOq8nO58",
    "genre": "Pop Punk, Power Pop",
    "desc": "One day, you will get old and grey and your legs will ache and your stomach will turn its nose up at sliced deli meats and your beer will drop in ABV and God will laugh and bars will feel too crowded and cigarette smoke will still smell like heaven but give you hell and God will laugh and God will laugh and laugh."
  },
  {
    "rank": 37,
    "artist": "Masahiro Takahashi",
    "title": "In Another",
    "cover": "./albums2026/37.jpg",
    "videoId": "nHAo6hYLd64",
    "genre": "Chamber Jazz",
    "desc": "I am going to make up a quote now from legendary popsmith and dead person Brian Wilson: \"The Beach Boys always wanted to be a jazz group. I do not like Mike Love.\" and \"If anyone would like to spare me some cash, that would be great. I need to get some Robux.\""
  },
  {
    "rank": 36,
    "artist": "Growth",
    "title": "Under the Under",
    "cover": "./albums2026/36.jpg",
    "videoId": "BEogEfRerHQ",
    "genre": "Progressive Death Metal, Dissonant Death Metal",
    "desc": "Let us imagine a pale, thin man with sticky, gelatinous hair product deep in his roots, wearing jeans that tent out like a camper’s retreat and sunglasses that have all 5,000 Powermen jealous. Then give him a prog-metal album and watch his head explode into 1,000 Powerman 5000 sunglasses, and the world would retreat inward inside of a cosmic blast, forever and ever, always bleeding energy."
  },
  {
    "rank": 35,
    "artist": "Tinashe",
    "title": "POPSTAR",
    "cover": "./albums2026/35.jpg",
    "videoId": "mUWFIlDRDB4",
    "genre": "Alternative R&B, Contemporary R&B",
    "desc": "Let us pray. Heavenly Father, we humbly beseech Thee to grant Taylor Swift the mega-yacht for which she so fervently saves, and may Thy divine grace descend upon the world of pop music, restoring unto it the joy, wonder, and artistic spirit it has so tragically lost. Deliver us, O Lord, from rhymes involving automobiles and the incessant chimes of Target advertisements. Through Christ our Lord. Amen."
  },
  {
    "rank": 34,
    "artist": "Dinosaur Jr.",
    "title": "There Near",
    "cover": "./albums2026/34.jpg",
    "videoId": "2De1kICUjTA",
    "genre": "Slacker Rock",
    "desc": "P.S. Lord, we beseech Thee to watch over my friend Dinosaur’s son, Jr., and let no ill will befall him, so that the music may continue to flow as smoothly and richly as an aged red wine. Amen."
  },
  {
    "rank": 33,
    "artist": "Interpol",
    "title": "This Mirror Weighs a Ton",
    "cover": "./albums2026/33.jpg",
    "videoId": "GoQ5f1lYmLM",
    "genre": "Post-Punk",
    "desc": "If the mirror weighs a ton, then you better invite some friends to help you carry it. And then afterwards, you can open some beers and listen to Interpol's Masterpiece Turn on the Bright Li- Whats that? They did what? Again? Oh dear... Well this news is overwheling. It appears you may as well chop off my legs at the knees because I longer have use for them and need to sit a spell."
  },
  {
    "rank": 32,
    "artist": "Work Money Death",
    "title": "A Portal To Here",
    "cover": "./albums2026/32.jpg",
    "videoId": "KFfROhnbZN0",
    "genre": "Spiritual Jazz",
    "desc": "Work Money Death. I heard that, brother."
  },
  {
    "rank": 31,
    "artist": "Kenny Mason",
    "title": "BULLDAWG",
    "cover": "./albums2026/31.jpg",
    "videoId": "gDzZ3TeG-DY",
    "genre": "Hip Hop",
    "desc": "\"By 19, after a brief stint working at Krispy Kreme and later Best Buy, Kenny realized neither job was his path and fully committed to pursuing music as a career.\" Guy was addicted to working at shops that use alliteration."
  },
  {
    "rank": 30,
    "artist": "Westside Cowboy",
    "title": "It Goes On",
    "cover": "./albums2026/30.jpg",
    "videoId": "Pq6XgA1B5GA",
    "genre": "Indie Rock, Alt Country",
    "desc": "Either Westside Cowboy will explode become an important milestone in Rock music and inspire others to learn to stop worrying and love the guitar or they will implode and the members will go on to release solo albums with varying results."
  },
  {
    "rank": 29,
    "artist": "Auscultation",
    "title": "IV",
    "cover": "./albums2026/29.jpg",
    "videoId": "Y0WzJRsqEUQ",
    "genre": "Outsider House",
    "desc": "Robots, lights, space, time, plinks, plonks, boops, beeps, winter in a car driving at night, summer on a bike at sunset, an all encompasing world inside of a bag ready to be thrown into another bag thats going to a pool party with people who work out enough for you to notice."
  },
  {
    "rank": 28,
    "artist": "SUSS",
    "title": "Counting Sunsets",
    "cover": "./albums2026/28.jpg",
    "videoId": "riX72KY7du8",
    "genre": "Ambient Country",
    "desc": "\"It's like I told you last night son. The earth is mostly just a boneyard. But pretty in the sunlight, he added.\""
  },
  {
    "rank": 27,
    "artist": "Cola",
    "title": "Cost of Living Adjustment",
    "cover": "./albums2026/27.jpg",
    "videoId": "1EPGXGiAztw",
    "genre": "Post-Punk",
    "desc": "Have you heard this album? Have you heard this album? Have you heard this album? Have you heard this album? Beautiful album today. Beautiful album today. Beautiful album today. Beautiful album today. Hows the album? Hows the album? Hows the album? Hows the album? Beautiful album today. Beautiful album today. Beautiful album today. Beautiful album today."
  },
  {
    "rank": 26,
    "artist": "Ulrika Spacek",
    "title": "EXPO",
    "cover": "./albums2026/26.jpg",
    "videoId": "RhM09Qpy2Sw",
    "genre": "Psychedelic rock",
    "desc": "Laguardia isnt just an airport I have never been inside of. It was also a The Bends era Radiohead (to use a term I used earlier) Indie Landfill-eqsue band who released one album that absolutely rocked. Spirit of the Beehive is not just a Spanish Drama directed by Victor Erice, its also one of the great bands making music today. Now make them kiss."
  },
  {
    "rank": 25,
    "artist": "Olympic Deth",
    "title": "Peace Album",
    "cover": "./albums2026/25.jpg",
    "videoId": "9Ez-HvUr5MA",
    "genre": "Noise Rock",
    "desc": "Sonic Youth is wasted on the old and that can be taken from someone closer to the back half of whatever this all is and where beer is the only thing willing to reaffirm a pleasant existence outside of a decent Sunday nap."
  },
  {
    "rank": 24,
    "artist": "Widowspeak",
    "title": "Roses",
    "cover": "./albums2026/24.jpg",
    "videoId": "oACL8hDoWtI",
    "genre": "Dream Pop",
    "desc": "You gotta listen to Roses by Widowspeak on a porch with a beer. You just have to. I did make up those rules. I am the king shithead of shit mountain and I command you to listen to Roses by Widowspeak on a porch with a beer."
  },
  {
    "rank": 23,
    "artist": "Dresch Quartet",
    "title": "Keskeny ösvény",
    "cover": "./albums2026/23.jpg",
    "videoId": "2kgCVPLWCQQ",
    "genre": "Spiritual Jazz, Chamber Jazz",
    "desc": "When there is smoke, there are cigarettes. When there is Jazz, there is smoke. And when there are cigarettes, there is jazz. At least this is what I said to myself over and over again trying desparately to understand what the guy singing on \"Milicek, Milicek — Kóré Géza emlékére\" is saying. To answer the question you want to ask: I did have to google + copy and paste to get all the accent aigu's and umlaut's in the song and album title."
  },
  {
    "rank": 22,
    "artist": "heavensouls",
    "title": "“cantu” of the sower/westside trapped",
    "cover": "./albums2026/22.jpg",
    "videoId": "GnT92Cb76xU",
    "genre": "Glitch, Afrobeat, Jazz-Funk",
    "desc": "I have been moving around in my mind how these albums were made and I am happy to report that I still am not sure how they were made. We are just going to land on divine insturmentation."
  },
  {
    "rank": 21,
    "artist": "The Avalanches",
    "title": "No Bad Memories",
    "cover": "./albums2026/21.jpg",
    "videoId": "DFHcMIbq0nA",
    "genre": "Plunderphonics, Nu-Disco",
    "desc": "Like a yodeling narcissist burping the air from his lungs onto a snowy mountain, The Avalanches are back and they rolled over every town and shop and resort. There are no survivors. Services will be held Friday."
  },
  {
    "rank": 20,
    "artist": "Westside Gunn",
    "title": "HEELMATIC",
    "cover": "./albums2026/20.jpg",
    "videoId": "CDCiwCY5eQs",
    "genre": "Hip Hop",
    "desc": "It takes a brave man to admit when he cannot mimic machine gun sounds with his mouth and it takes an even braver man to admit that he is that brave man sitting alone staring at the wall in between vibrating his lips wildly like a concussed cartoon character from the 40s try to make machine gun noises with his mouth."
  },
  {
    "rank": 19,
    "artist": "Max Richter",
    "title": "While The Flood Rages",
    "cover": "./albums2026/19.jpg",
    "videoId": "uZf2jkCI6Fo",
    "genre": "Modern Classical, Ambient",
    "desc": "\"This time he had clearly distinguished one phrase rising for a few moments above the waves of sound. It had immediately proposed to him particular sensual pleasures which he had never imagined before hearing it, which he felt could be introduced to him by nothing else, and he had experienced for it something like an unfamiliar love.\""
  },
  {
    "rank": 18,
    "artist": "Converge",
    "title": "Love Is Not Enough/Hum of Hurt",
    "cover": "./albums2026/18.jpg",
    "videoId": "qxelfxGa2oo",
    "genre": "Metalcore",
    "desc": "CONVEERRRRRRGE"
  },
  {
    "rank": 17,
    "artist": "Avalon Emerson & the Charm",
    "title": "Written into Changes",
    "cover": "./albums2026/17.jpg",
    "videoId": "wg7zmUBZErA",
    "genre": "Indie pop",
    "desc": "What compels someone to write a song called \"How Dare This Beer\"? Where does one get the nerve to write downtempo pop music as if it was the beers fault? Why is shawty so sad and so confident at the same time? What ever did the beer do?"
  },
  {
    "rank": 16,
    "artist": "Carly Rae Jepsen",
    "title": "Day and Night",
    "cover": "./albums2026/16.jpg",
    "videoId": "UJC6k9dZOTU",
    "genre": "Dance-Pop, Alt-Pop",
    "desc": "You grow up thinking Christopher Cross is a stuffy cornball, music for recently divorced single dads trying to show their sensitive side on a date with a woman who knows he dresses like he’s nursing a light beer on the couch during Sunday football. You die knowing Carly Rae Jepsen mined the right vein of popular ore, and that she’ll keep mining it until the day you realize Christopher Cross actually rocks, and long after."
  },
  {
    "rank": 15,
    "artist": "Loidis",
    "title": "From The Toolkit Of Lovers",
    "cover": "./albums2026/15.jpg",
    "videoId": "IM3iRdwBMwQ",
    "genre": "Microhouse, Dub Techno",
    "desc": "Brian Leeds aka Huerco S., Pendant, Loidis, and Royal Crown of Sweden, runner of the West Mineral Ltd label and all around mystery makes good on his promise to blow me away nearly every year with whatever he is doing."
  },
  {
    "rank": 14,
    "artist": "Hana Stretton",
    "title": "tiarn",
    "cover": "./albums2026/14.jpg",
    "videoId": "7yI1bWVKGf4",
    "genre": "Ambient, Contemporary Folk",
    "desc": "Picture this: you're hungover at a bar inside a third-rate casino, reading The Pearl and chasing the hair of the dog that bit you, while listening to some of the most beautiful seaside auditory poems someone could make, presumably, with Ableton and a collection of found sounds."
  },
  {
    "rank": 13,
    "artist": "Denzel Curry & Kenneth Blume",
    "title": "ii",
    "cover": "./albums2026/13.jpg",
    "videoId": "V4D7mE9DHz8",
    "genre": "Hip Hop",
    "desc": "(What I'm about to say is essentially dressing a straw man in an enemy's clothes just to make a point) but no one will admit that the albums that lock onto you are the ones that take repeated listens to decipher their magic."
  },
  {
    "rank": 12,
    "artist": "Julia Holter",
    "title": "Materia",
    "cover": "./albums2026/12.jpg",
    "videoId": "Zaog_A3G9YE",
    "genre": "Art Pop, Ambient",
    "desc": "It's a shame you have a better chance of a deer tick attaching itself to you while wandering the woods than of stumbling upon whatever wooded pagan ritual Julia Holter is doing with her entire catalog."
  },
  {
    "rank": 11,
    "artist": "Stickerbush",
    "title": "Leaper",
    "cover": "./albums2026/11.jpg",
    "videoId": "pUMtCVwKPCo",
    "genre": "Glitch, Sound Collage",
    "desc": "Leaper turned out to be the best name for this album, considering Stickerbush (not to be confused with Gavin Rossdale's Bush), given its ability to, I don't know, man... jump around a lot?"
  },
  {
    "rank": 10,
    "artist": "Soli City",
    "title": "Poetics of a New Estate",
    "cover": "./albums2026/10.jpg",
    "videoId": "br9_eU9g-QI",
    "genre": "Modern Classical, Post-Minimalism",
    "desc": "Memory-holed sound-design freaks The Books live in the hearts of many listeners of the memory-holed WNYC “ange” NPR podcast Radiolab, as well as deep inside Soli City. It’s a relief to finally have an analogue for this feeling after many years of trying to capture it lying on my back staring at my phone alone at 2am."
  },
  {
    "rank": 9,
    "artist": "Neurosis",
    "title": "An Undying Love for a Burning World",
    "cover": "./albums2026/9.jpg",
    "videoId": "qRIHbxVdcqc",
    "genre": "Atmospheric Sludge Metal",
    "desc": "When identifying something as brutal, a common move is to put an umlaut over the u, like brütal. What if an album needed an umlaut over every letter that permits one, just to demonstrate how b̈r̈üẗäl̈ it was?"
  },
  {
    "rank": 8,
    "artist": "Bill Callahan",
    "title": "My Days of 58",
    "cover": "./albums2026/8.jpg",
    "videoId": "8AwzLb8jdhg",
    "genre": "Singer-Songwriter, Americana",
    "desc": "When I’m really sick, my voice drops three octaves. This foghorn effect is the only upside, and it doesn’t outweigh the downsides of being sick: death without the darkness. A sick Bill Callahan would be terrifying, and I’d rather not think about it with the lights off."
  },
  {
    "rank": 7,
    "artist": "Angelo De Augustine",
    "title": "Angel in Plainclothes",
    "cover": "./albums2026/7.jpg",
    "videoId": "gJKPVGxmbS4",
    "genre": "Singer-Songwriter, Chamber Folk",
    "desc": "Angelo De Augustine has always been not a poor man's Sufjan Stevens but the best harvest from the garden Sufjan planted when he admitted he knew the names of only two U.S. states."
  },
  {
    "rank": 6,
    "artist": "Jeremiah Chiu",
    "title": "Edge Conditions",
    "cover": "./albums2026/6.jpg",
    "videoId": "up-Zfw80x3U",
    "genre": "Progressive Electronic",
    "desc": "Some people are born with a sweet tooth for music, crafting instantly gratifying two to three minute pop monoliths. A small percentage of them hide the sugar so deep inside that, if the music cupboard isn't tended, it hardens into one giant lump."
  },
  {
    "rank": 5,
    "artist": "Quiet Light",
    "title": "Blue Angel Sparkling Silver 2",
    "cover": "./albums2026/5.jpg",
    "videoId": "0NJ1JvwMb-s",
    "genre": "Ambient, Alt Pop",
    "desc": "George Clanton gets into a bar fight with Grouper while everyone waits for Frank Ocean to come out of the john and The Durutti Column plays the Sex and the City pinball machine in the corner waiting for someone to notice or whatever the fuck."
  },
  {
    "rank": 4,
    "artist": "Boards of Canada",
    "title": "Inferno",
    "cover": "./albums2026/4.jpg",
    "videoId": "0gVuRo5kicY",
    "genre": "Downtempo, IDM",
    "desc": "We sent that gold record into space years ago entirely too late. We could have added Inferno to the ship. The aliens aren't going to fuck with us now."
  },
  {
    "rank": 3,
    "artist": "Protomartyr",
    "title": "Hotel Usona",
    "cover": "./albums2026/3.jpg",
    "videoId": "tjViapTpqlA",
    "genre": "Post Punk, Art Punk",
    "desc": "“Yeah, this one is the thinking man’s Viagra Boys,” I say, pointing at no one in particular in a room that could use some straightening up. It’s also worth noting the muscle I pulled in my arm, jabbing my finger like Leonardo DiCaprio in a gif as fast as I could at the car in front of me at 6:35 AM on the drive back from Lawrenceburg, Indiana (you don’t have to go; they don’t have good liquor stores) when Joe Casey name-dropped Cincinnati."
  },
  {
    "rank": 2,
    "artist": "Chat Pile",
    "title": "Who Loves the Sun",
    "cover": "./albums2026/2.jpg",
    "videoId": "kIfoN_Q1TIY",
    "genre": "Noise Rock, Sludge Metal",
    "desc": "I am tucked between a bathroom stall for emergencies only and the whiff on the wind of a trash facility (positive). If Kid Rock (negative) begged us to get the pit to try and love someone, Chat Pile asks us to dismantle and scuff the pit with voracious fervor, like the meathead you are and will forever be."
  },
  {
    "rank": 1,
    "artist": "Star Moles",
    "title": "Highway To Hell",
    "cover": "./albums2026/1.jpg",
    "videoId": "0E8_CvN1BgE",
    "genre": "Chamber Folk",
    "desc": "There's always room to grow, but the better you get, the smaller that room becomes. When an album's tracks roll into each other like waves and its instruments talk to each other like brothers, the room shrinks to zero and you find yourself between four walls with no reason to leave."
  }
],
      currentPage: 1,
      itemsPerPage: 10,
    };
  },
  computed: {
    reversedAlbums() {
      return this.albums.slice();
    },
    paginatedAlbums() {
      const start = (this.currentPage - 1) * this.itemsPerPage;
      const end = start + this.itemsPerPage;
      return this.reversedAlbums.slice(start, end);
    },
    totalPages() {
      return Math.ceil(this.albums.length / this.itemsPerPage);
    },
  },
  methods: {
    goToPage(page) {
      this.currentPage = page;
      this.scrollToTop();
    },
    nextPage() {
      if (this.currentPage < this.totalPages) {
        this.currentPage++;
        this.scrollToTop();
      }
    },
    prevPage() {
      if (this.currentPage > 1) {
        this.currentPage--;
        this.scrollToTop();
      }
    },
    scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: "smooth",
      });
    },
  },
};
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Geist+Mono:wght@100..900&display=swap");

* {
  font-family: "Geist Mono", serif;
}

.main-title {
  font-size: 70px;
  text-align: center;
  margin-bottom: 10%;
}

.ranking {
  font-size: 70px;
  color: #677c8a;
  align-content: start;
}

.rank-title-artist {
  display: flex;
}

.title-artist {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-left: 2.5%;
  margin-bottom: 3%;
}

.album-details {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-left: 3%;
  margin-bottom: 4%;
}

.album-list {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
}

.album-list h1 {
  text-align: center;
  margin-bottom: 20px;
}

.title {
  font-size: 30px;
  font-style: italic;
  font-weight: 200;
}

.artist {
  font-size: 30px;
  font-weight: 600;
  text-transform: uppercase;
}

.genre {
  font-size: 14px;
  border-top: 1px solid black;
  color: #949292;
  font-weight: 500;
}

.rank {
  font-size: 50px;
  font-weight: bold;
  margin-right: 60px;
  border-radius: 50%;
  border: solid 2px black;
  padding: 2%;
  background-color: aliceblue;
}

.album-content {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
}

.album-cover {
  width: 300px;
  height: 300px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 15px;
}

.video-wrapper {
  position: relative;
  padding-bottom: 56.25%;
  height: 0;
  overflow: hidden;
  max-width: 100%;
  background: #000;
  border-radius: 8px;
  margin: 15px auto;
}

.video-embed {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: none;
}

.desc {
  font-size: 16px;
  margin-bottom: 3%;
  text-indent: 6%;
  margin-right: 6%;
}

.music-for {
  margin-right: 6%;
}

.divide {
  border-bottom: 0.5px solid #949292;
  margin-top: 6%;
  margin-bottom: 6%;
  width: 100%;
}

.pagination {
  display: flex;
  justify-content: center;
  margin: 20px 0;
}

.pagination button {
  margin: 0 5px;
  padding: 10px 20px;
  cursor: pointer;
  box-shadow: 0 2px 4px rgb(43, 46, 40);
  color: #0d0d0e;
  background-color: aliceblue;
}

.pagination button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}

.pagination button.active {
  font-weight: bold;
  text-decoration: underline;
}

@media only screen and (max-width: 1000px) {
  .main-title {
    font-size: 30px;
    margin-bottom: 10%;
  }

  .album-content {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .video-wrapper {
    max-width: 725px;
  }
}

@media only screen and (max-width: 600px) {
  .video-wrapper {
    max-width: 400px;
  }

  .main-title {
    font-size: 25px;
  }

  .title {
    font-size: 22px;
  }

  .artist {
    font-size: 25px;
  }

  .ranking {
    font-size: 70px;
    text-align: center;
  }

  .genre {
    font-size: 13px;
    margin-bottom: 6%;
  }

  .desc {
    font-size: 17px;
    margin-right: 0%;
  }

  .music-for {
    font-size: 15px;
    margin-right: 0%;
  }

  .rank-title-artist {
    display: flex;
    flex-direction: column;
  }

  .pagination button {
    margin: 0 5px;
    padding: 3px 7px;
    cursor: pointer;
    box-shadow: 0 1px 1px rgb(43, 46, 40);
    color: #0d0d0e;
    background-color: aliceblue;
  }
}
</style>
