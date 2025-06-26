# Week 4

### Labs - Serial/to Unity
It was a bit of a pain to connect BNO55 and get the value read as the pinout says to connect SDA and SCL to Analogue pins and it doesn't work. The solution is actually pretty simple, connect SDA and SCL directly onto Arduino pins!!

<img width="750" alt="Screenshot 2025-06-25 at 5 35 46 PM" src="https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/762e0b35-91c3-49b1-9dbb-a394a9c912ae">

<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/98f9ce07-c339-4d74-8135-313f28dd2e02" height = 500>
<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/c0b2674a-77e0-4722-8ebc-58c93898bb8b" height = 500>



---

### Reading & Reflections
[Music Object, Substance, Organism (GDC 14)](https://vimeo.com/90271157)
- This video explaination is very trippy and some sentences even sounds like a joke. Not in a bad way but its just that I'm not sure which part to take seriously. Well, I like the Mickey Mousing terminology on play first then sounds follow. The idea of that everything is a touch as well...even seeing 

[Designing Videogames For a More Mindful World | Robin Arnott | TEDxLinz](https://www.youtube.com/watch?v=kfd8HtQq67g)
- Just magical, love love love. His story on developing his path towards video game and VR is just so good. His spiritul experience from the Ohmmm that led to a new additional approach to his practice is just beautiful. I do appreciate him a lot and it is very inspiring as I do share the same conceptual approach to my design of wanting to create and communicate a certain experiences/emotions/ into design. Plus, the ultimate goal is hoping that that piece of work will create a good impact onto the audience.

---

### Project Development

I just realised that I do not have to necessarily make a game. So I think it fits perfectly with my idea on my Yarnivore experience of just walking through the stash and feeling overwhelm by all the amazing choices of my taste yet exciting. Communicating through using colourful yarns and different textures/fibres

Also, speaking with Lieven on which input should I use for my microcontroller. He suggested either the accerelometer or better, an absolute orientation sensor [in which is not available at the moment at PR].

Testing the accerelometer
<video src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/ac30647f-7486-4578-a42b-9ab766e25110"> 



<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/58b6b006-97b2-469b-aad2-f1ffab36ca4e" height = 300>
<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/e5c6c4cc-a963-421e-ae1f-b3c8d6178e0c" height = 300>




- My idea for the controller would be resembling an antique yarn winder shape of a stick with a handler;

<img height="400" alt="Screenshot 2025-02-12 at 5 08 03 PM" src="https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/f416a755-2fd6-42f5-b728-e94715f9686c">
<img height="400" alt="Screenshot 2025-02-12 at 5 06 12 PM" src="https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/d25b062d-bf6a-4f1b-b753-98903769c890">



- Harvesting cardboard from my work, my cardboard has a pleasant Tfl experience.
<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/f10c89bb-4662-4a98-9a11-d317eee86406" width = 500>


- My cardboard prototype in which I'm very happy about- the center fits the sensor

<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/0a45457b-770a-4b66-b797-f5593d989c66" height =350>
<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/090e6c8b-c02d-47b2-a7ae-35eaf64d9d1c" height =350>

- Well, I have to take one leg out of my controller in order for the accelerometer to be able to fit in. Since I only need one side of the accelerometer, I just pierce the rest of the pins on the other side onto the cardboard.

<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/624aa4f7-a408-452f-af6c-30dcfce8bc4f" height =400>

I mainly use this [tutorial](https://www.youtube.com/watch?v=rxa4N4z65pg&list=PL0ef0Y6YsqdGJAamby5C7CAz7OsMqyG3Y&index=4) to get the "gliding" movement as Advait only has the distance sensor option.

https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/710ed2a3-a6ac-4eb8-b406-f39a48fe1fa5


### Project Development 2.0 - Episode: Rant on Unity 
- Material/Texture: I know there's gazillion videos on YouTube that explains on how to export 3D scan objects into Unity with texture and material. I tried everything and it DOES NOT WORK. It was a big moment for me as I was planning to 3D scan my yarn stash one by one using PolyCam. Even Polycam posted a video on how to import it on-to Unity. However, I do not have a subscription and not planning to [paid enough for others] and Polycam's tutorial that works was exporting OBJ files directly in which only available with subscriptions. I tried religiously with opening Polycam glt file into Blender and tried to manually bake the texture. Yeah, still doesn't work when export to Unity for some ridiculous reason. It work in Unreal Engine right away.



<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/96ac3e61-3f98-4796-8b6c-0b6e545464af" height =350>
<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/c4e531b0-00e8-41a3-9fe4-5b5b783f9e26" height =350>

- My revolutionary solution was to instead create a sphere and get those yarn's product pictures [the ones i have at home] from the yarn shop website and put it as "albedo" in my spheres
<img src = "https://git.arts.ac.uk/18034563/Responsive-Environments-Blog-2024/assets/1313/6403809d-cd2f-49a7-9711-dbf551fa3db9" width =500>

- Needing a whole block of code to create one **interaction**? I don't get it
- Interface is ugly
- The Rigid Body mesh is not intuitive. So does when it comes to applying Physics

  Thank you for reading ☺️ 
