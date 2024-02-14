# Design

## Concept

After we discussed what data we wanted to collect as a team, I started to think about my own individual web app. Our subject is travelling so my idea is to create a travel blog that gives people inspiration for their next trip. The idea is to blog my own travel experiences but also the items that are still on my bucketlist. By bringing these two together I hope to inspire visitors for their next trip. 

## Name

Travellin

## List of requirements

* Toggle button to switch between my experiences and my bucketlist items
* Clickable cards
* Popup with content

## Sketches

![IMG_1495](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/910ffa4c-109c-4d81-9a2b-0ceeef6676f0)
![IMG_1496](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/fd12d5f1-beb7-4247-b368-014f9db598fc)
![IMG_1497](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/b241eaba-1af8-4bbe-9107-6044fafaf8a1)
![IMG_1498](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/4690c8d9-2184-45e1-a877-cbd360278843)

## Wireframe

![Frame 1](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/918df747-4be5-4178-8d40-efacac590768)
![Frame 2](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/f36a7d5e-66c3-478d-9227-0aa6589481ca)
![Frame 3](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/d29c900a-a70b-40d8-8d4f-507cb0959ffa)
![Frame 4](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/648d449d-1c78-4f1e-b95e-fef8abd60f1c)
![Frame 5](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/bc8ef178-c099-44ec-b1ff-36c40cc53ee4)

## Design

![design](https://github.com/lynnwolters/web-app-from-scratch-lynnwolters/assets/47858242/173e676a-3001-40be-b1ae-d490dbdf5054)

# Development

## Build method
Before I started building I thought of what would be the best way to build this application. We had one requirement: it should be build with vanilla HTMl, CSS and JS. At my internship I learned object oriented programming. This is a nice way to communicate between files and exactly what I needed since I was planning to build dynamic pages and work with the same data in different files. I also had functions I wanted to break apart but that needed to communicate with each other. So I build a class named 'App' where I would initialize the other logic. I initialized the App class in the index.js which is connected to my index.html. The app will be initialized on DOMContentLoaded. So everytime there is a change in page the logic will reload so it will be available to use. 

<img width="409" alt="Scherm­afbeelding 2024-02-14 om 19 40 46" src="https://github.com/lynnwolters/WAFS-individuele-website/assets/47858242/32e832c8-fd77-4b7b-af32-81a343098552">

<img width="541" alt="Scherm­afbeelding 2024-02-14 om 19 40 34 1" src="https://github.com/lynnwolters/WAFS-individuele-website/assets/47858242/b5af918a-a9f9-4c55-9007-7dd9a1a3ff78">

## Data fetching method

I had some problems with using the data in other files. Because I wanted to make use of object oriented programming I had to export and import the functions / variables / parameters. I thought I could just import the class into the file I wanted to use but that didn't work. I logged a lot in the console and got a lot of undefined messages. I asked for help from Marten but unfortunately he didn't know the answer at that time. So after trying every possible solution I finally found it at the end of the day. Because I was fetching data in a different file I had to not only export the function but also bring the async await function with it. Everytime I want to fetch data it has to wait until there is a response, that response didn't come when I didn't bring the async await function to the other file which is very understandable. 🙃

## Semantics

For the semantics I really thought of what is the best HTML element I can use for what I want to build. Sometimes it was difficult to judge because there are moments where you don't really have the element for it. So when that happened I chose the best possible solution. I also made sure to validate the HTML which came out fine. There were a few errors and warnings but for the readability with the screenreader it would be better to keep the HTML elements I originally chose. I made sure that every alt tag was filled in, that there were no empty links and that I used a and button elements correctly. I also used as little divs as possible, only when I had to group a few items where a list or other HTLM element wasn't a logical solution. Because I almost only used semantic elements I also only used CSS selectors in my CSS files.

<img width="1329" alt="Scherm­afbeelding 2024-02-14 om 19 55 18" src="https://github.com/lynnwolters/WAFS-individuele-website/assets/47858242/54b8d34e-ff56-4352-beba-25d284d347ab">

## Accessibility 

First of, I made sure to check the checklist of https://www.a11yproject.com/checklist/. I could check almost every checkbox except a few that I fixed later in the day. I also tested my app with the screenreader. I could read trough the app in a logical order and the descriptions were clear. Last but not the least I checked on color blindness with the Google Chrome extension Colorblindy. During this test I didn't find any elements that were hard to see. Check the test results below: 

### Monochromacy / Achromatopsia
<img width="1407" alt="Scherm­afbeelding 2024-02-14 om 20 03 46" src="https://github.com/lynnwolters/WAFS-individuele-website/assets/47858242/08120514-6bc9-477d-995f-b3d801393690">

### Red-Weak / Protanomaly
<img width="1399" alt="Scherm­afbeelding 2024-02-14 om 20 04 00" src="https://github.com/lynnwolters/WAFS-individuele-website/assets/47858242/1ca5440e-240c-486b-a108-88d11a1ee3a9">

### Blue-Blind / Tritanopia
<img width="1407" alt="Scherm­afbeelding 2024-02-14 om 20 04 16" src="https://github.com/lynnwolters/WAFS-individuele-website/assets/47858242/186379dc-bde5-4e1f-a1d4-cbc5767cf974">
