Link to Design Process: https://github.com/UQdeco3500/Monalisa/wiki/Design-Process

## 4-1 Main Design Process
Our design process extended through the entire semester, including:
1. Literature Review
* Visitors frequently find it challenging to fully immerse themselves in the atmosphere and cultural aspects of an artwork without a grasp of its contextual background (Pollalis et al., 2018). 
* For the younger generation, a visit to an art gallery extends beyond mere appreciation of artistic expressions (Suess, 2018).

2. Conducting user research through [observation](https://github.com/UQdeco3500/Monalisa/wiki#observation)  for exploring insights into visitor behavior in art galleries, especially regarding their interaction with the provided technology and various engagement tools.

We found several aspects as follows:
* Navigational Assistance: Visitors can access a digital gallery map by scanning a QR code at the entrance, and exhibition flyers are also available.
* Informational Resources: Specific artworks feature website URLs, directing to online content that provides further details about the pieces or the artists.
* Social Engagement Initiatives: The gallery offers drawing materials to enhance visitor interaction, and encourages sharing on social media using designated hashtags.

3. Conducting user research through [interview](https://github.com/UQdeco3500/Monalisa/wiki#2-3-interview-questions). At this stage, our system is designed to enhance social interaction with features such as a `social sharing playground`, where visitors can discuss artworks with peers.

We identified several key aspects as follows:
* Underscore the psychological values that visitors prioritize for a fulfilling art gallery experience.
* Assess the level of interest among visitors regarding the adoption of advanced technology within art galleries.

4. Creating [sketch](https://github.com/UQdeco3500/Monalisa/wiki/Sketches-of-low%E2%80%90fidelity-prototype) and [low-fidelity prototypes](https://github.com/UQdeco3500/Monalisa/wiki#2-5-sketches-of-low-fidelity-prototype) based on the insights and findings in user research.
5. Developing [mid-fidelity prototypes](https://github.com/UQdeco3500/Monalisa/wiki#3-1-mid-fidelity-prototype)
6. Conducting [user testing](https://github.com/UQdeco3500/Monalisa/wiki#3-2-user-testing). 
* We discovered that user responses were predominantly positive, particularly regarding the feature of expressing their emotions through emojis. 
* Based on the feedback received, we made several iterations, including adding the capability to adjust lighting levels on the interface and providing instructions for new users.
7. Iterated the prototypes based on the user testing and conducting [Final development](https://github.com/UQdeco3500/Monalisa/wiki#4-4-development-in-final-product)

Detailed information for each stage is accessible through the records of the stand-up meetings in [Homepage](https://github.com/UQdeco3500/Monalisa/wiki).

## 4-2 Overall Project Summary

Context: Art galleries

Target Audience: Novice and young visitors who are not familiar with art

Aim:
* Enhance the art gallery experience with more digital interactivity.
* Guide users through the fundamentals art in a simple, straightforward manner.

How:
* Provide selected, personalized pieces of information for each visitor based on the feedback they give, as opposed to overwhelming them with the entire background story.
* Help visitors navigate the gallery with a 3D map interface on a portable device.
* Create a shared experience by enabling visitors to view other people's impressions on the artworks.

Mobile Aspect:
* Location-specific (only usable within the art gallery)
* Context-aware

Social Aspect:
* Synchronous use (individual feedbacks are tabulated and the percentages are shown to all visitors)

## 4-3 Evolution of Ideas and Justification

1. Change in target user group

At first, we fixed our focus on developing this project for users in a certain age range. After receiving feedback from the teaching team following Week 6 presentation, who suggested that we should have a more quality-based user group, we decided to change our target audience to young people who have little knowledge of art instead. This decision is supported by the following literature reviews.

* The amount of opportunities and exposure towards art instruction, museums, workshops, and such, an individual receives will influence their aesthetic response (Salkind & Salkind, 1997).
* While gender alone, and both gender and age, show significant difference in aesthetic preference, age on its own does not have the same effect (Salkind & Salkind, 1997).
* There is a lack of sense of belonging and inclusion among young people in art galleries due to feelings of not being cultured, educated, or sophisticated enough (Mason & McCarthy, 2006).

2. Change in the mechanism of artwork suggesting for users

Initially, we thought that after a user viewed an artwork, the system should direct them to another piece that has similarities with the previous one. However, the teaching team pointed out that this contradicts the nature of learning about art, which is to explore, and is therefore too restrictive. Taking this into account, we decided to allow users the freedom to choose by themselves which artwork they want to view next. This change was also established on the following literature research.

* Preference is a complex matter and is determined by many different aspects, including but not limited to cultural values and past experiences (Salkind & Salkind, 1997).
* "All art is in part about other art" (Barrett, 2000, p. 6).

3. Introduction of a social functionality to the system

When we first developed a concept for our project, it was very much mobile but lacking the social aspect. We decided that a way to make art gallery visits a shared experience among visitors, we could collect their thoughts about the artworks and make them visible to other visitors. This was the thought process behind our emoji reaction page idea. The decision was based on the following literature reviews.

* It is important to involve people in interpreting art, and the interpretation of art is a communal experience (Barrett, 2000).
* "To interpret a work of art is to respond to it", and "feelings are guides to interpretations" (Barrett, 2000, p. 6).
* For the younger generation, exploring an art gallery goes beyond simply appreciating artistic creations (Suess, 2018).
* Young people show desires for virtual gallery tours and in-gallery activities they can participate in (Mason & McCarthy, 2006).

## 4-4 Development in final product - Monalisa

Link to the Github repository URL: https://github.com/UQdeco3500/Monalisa

Based on the extensive feedback and insights gleaned from our prototype testing and evaluation, we are venturing into designing an interactive prototype using Unity. 

1. **More Intuitive Transitions**: 

As we observed that users required time to acclimate when transitioning between different pages, our Unity design will emphasize intuitive, seamless navigation with clear visual cues. For example, once detect that the user is walking towards an artefact, the pop up screen is activated. This ensures users always know where they are within the application and what they can do next.

https://github.com/UQdeco3500/Monalisa/assets/92884378/6c62d8e9-dd5f-4fea-95cd-6ffc23bfcde0

2. **Enhanced Feedback Mechanisms**: 

Building on Unity's robust capabilities, our prototype will provide immediate feedback to users' interactions, furthering their sense of immersion and connection with the art (and other users will be done in future work).

https://github.com/UQdeco3500/Monalisa/assets/92884378/3623bf3d-4b17-422e-8291-3081c72fc63e

After receiving feedback from Professor Lorna, it became clear that a Unity website alone wouldn't suffice. She emphasized the need to redesign the entire interface, aiming for a website that truly replicates the user experience of this portable device. In addressing the question, "What makes this device revolutionary in reshaping the art gallery experience?", the answer becomes apparent.

1. **Intuitive User Experience**

From the moment it's handed over to visitors stepping into the art world for the first time, it's evident that Monalisa is not just another electronic gadget. Designed with simplicity in mind, the device springs to life when in proximity to an artwork. Rather than overwhelming users with complex operations, Monalisa simplifies the interaction to a fundamental human emotion. It asks, "How does this painting make you feel?" - encapsulating the core essence of art appreciation.

<img width="1512" alt="Picture 1" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/7a4a42a6-1bf6-4a61-96a4-44768602c594">

2. **Personalized Art Insights**

Monalisa’s brilliance lies not just in its ability to register feelings, but also in its capability to respond to them. After the user selects an emotion, be it happiness, sadness, anger, or neutrality, the device tailors its feedback accordingly. This means the information Stephanie receives is not just generic. It’s attuned to her emotional response, allowing a richer and deeper connection with the artwork.

<img width="1512" alt="Picture 2" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/753cac48-ad2e-4499-aa4e-ae64bdcafbc3">
<img width="1512" alt="Picture 3" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/0cd6244f-7686-467c-80ce-eb7c1626a037">

3. **A Collective Artistic Pulse**

Yet, the Monalisa's prowess doesn't stop at personal interactions. As demonstrates in the following image, the device is constantly assimilating the collective emotions of all its users, offering an aggregated emotional perspective on the collection page. Visitors can now gauge the general sentiment towards an artwork, adding a layer of community-driven insights to their experience.

<img height="370" alt="Screenshot 2023-10-25 at 6 21 12 pm" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/38929839-d6f1-4820-b015-45e33057f52d">

<img width="1512" alt="Picture 4" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/1089430f-4154-4fbf-9e70-7fa3757c23b9">

Moreover, when users clicks into each pairing on the collection page, they are able to see the most detailed description of the paintings. (Based on User evaluation) 

https://github.com/UQdeco3500/Monalisa/assets/92884378/0b5d516c-6718-4b91-9120-3c53feb04ed7


4. **Immersive Navigation Capabilities**

For those who've ever felt disoriented in a vast gallery, the Monalisa is a game-changer. Its integrated 3D map, with a video manual (User evaluation results) and vivid detailing, ensures that every artwork, no matter how remotely placed, is accessible. The user can seamless navigation from one high-rated artwork to another is testimony to this impeccable feature.

<img width="1512" alt="Screenshot 2023-10-25 at 6 29 59 pm" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/1a7dc013-eea2-46d6-b650-e06a01b5159a">

<img width="1512" alt="Picture 5" src="https://github.com/UQdeco3500/Monalisa/assets/92884378/1918621f-0e03-4ae1-a0c9-e70fbc2277f2">

Monalisa, evolves from being a mere electronic companion to an integral part of the art appreciation process. It bridges the gap between novice explorers and seasoned aficionados, making the world of art relatable, engaging, and deeply personal. All in all, Monalisa doesn't merely present art; it immerses you in it. It's not about observing from a distance, but feeling, connecting, and engaging with every brushstroke. In the words of the creators, with Monalisa, you don't just see art – you feel it.

## 4-5 [User Testing Evaluation](https://github.com/UQdeco3500/Monalisa/wiki#6-user-evaluation-of-the-final-prototype)
Three participants, namely [Olivia](https://github.com/UQdeco3500/Monalisa/wiki#olivias-testing), [Gina](https://github.com/UQdeco3500/Monalisa/wiki#ginas-testing), and [Hung](https://github.com/UQdeco3500/Monalisa/wiki#hungs-testing), participated in a user testing session for the Monalisa prototype portable device. Employing the 'think aloud' method, they evaluated its functionalities based on the following tasks:
1. Selecting their preferred emoji.
2. Adding an artwork to their personal collection.
3. Switching to an alternative emoji.
4. Revisiting the collection page to observe any modifications.
5. Navigating the integrated 3D map to locate an artwork in an adjoining museum room."

### **User Testing Results for the final Monalisa Prototype**

The testing results from the Monalisa Device reveal positive feedback from the majority of the users, with some areas for improvement. The users' experiences indicate that the device's interface is intuitive for the most part, with a few suggestions to enhance usability.

### **Strengths**
1. **Emoji Selection:** All three participants found the emoji selection task intuitive. It's evident that the emoji-based feedback system resonates with users and facilitates a direct, simple interaction.

2. **Collection Feature:** Olivia and Hung found the 'Add to collection' feature user-friendly, highlighting its straightforwardness. This suggests that the mechanism for this feature is mostly clear and easy to understand.

3. **Live Updates:** The instant feedback and percentage updates on the collection page stood out as a positive aspect of the device. Users seemed to appreciate the real-time feedback, which seems to enhance their engagement levels.

4. **Flexibility:** All users were able to easily switch between different emojis, showing the system's adaptability to changing user preferences.

### **Areas for Improvement**
1. **3D Map Navigation:** 

Both Olivia and Hung experienced slight hesitations when using the 3D map. This indicates that while the feature is usable, there's room for enhancement, such as adding clearer markers or introducing an initial guide.

2. **Comprehensive Descriptions:** 

Gina's feedback about the desire for comprehensive artwork descriptions on the collection page could be invaluable in enriching user engagement and understanding.

Overall, the Monalisa Device, based on the results, appears to be a promising prototype with several strengths. While the users' feedback was predominantly positive, addressing the areas of improvement can make the device even more user-centric and enhance its market potential.

## 4-5 Limitations

1. The study was limited to art galleries in the Brisbane area, especially QAGOMA and UQ Art Gallery. Therefore, further research may need to be done to reaffirm the effectiveness design implementation we came up with if it was to be applied in a wider scale.
2. Our study did not cover digital art installments or collections.
3. Due to time constraints, we did not have the opportunity to implement a wider array of emojis to our pop-up question. This would potentially refine the process of chunking the background stories to be more specific to each piece of artwork.
4. It is worth studying how the incorporation of audio and music would improve our design.

## 4-6 Team Task Allocation

1. Observation, Interviews, Sketching, User Testing: all team members
2. Prototype
* Figma: Xiyao, Helena, Chun-Ying, Siang-Yao
* Unity: Lin Tseng
* HTML, CSS, JavaScript, PHP: Lin Tseng
* Gathering painting information: Helena
3. Literature Research: Helena, Chun-Ying
3. Week 6 Presentation
* Slides: all team members
* Speaker: Lin Tseng
4. Final Tradeshow 
* Poster Design: Siang-Yao, Chun-Ying
* Poster Content: Chun-Ying, Helena, Lin Tseng
* Flyer: Siang-Yao, Chun-Ying, Helena
* Promotional Video: Lin Tseng, Xiyao
* Speaker: Lin Tseng
5. Github Maintenance: all team members

## 4-7 References

Barrett, T. (2000). Studies invited lecture: About art interpretation for art education. Studies in art education, 42(1), 5-19. https://doi.org/10.1080/00393541.2000.11650471

Pollalis, C., Gilvin, A., Westendorf, L., Futami, L., Virgilio, B., Hsiao, D., & Shaer, O. (2018). ARtLens. Proceedings of the 2018 ACM Conference Companion Publication on Designing Interactive Systems. https://doi.org/10.1145/3197391.3205435

Mason, D. D. M., & McCarthy, C. (2006). “The feeling of exclusion”: Young peoples’ perceptions of art galleries. Museum Management and Curatorship, 21(1), 20–31. https://doi.org/10.1080/09647770600402101

Salkind, L., & Salkind, N. J. (1997). Gender and Age Differences in Preference for Works of Art. Studies in Art Education, 38(4), 246–256. https://doi.org/10.1080/00393541.1997.11650013

Suess, A. (2018). Instagram and art gallery visitors: Aesthetic experience, space, sharing and implications for educators. Australian Art Education, 39(1), 107-122.