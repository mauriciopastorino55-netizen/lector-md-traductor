# A look back at AI in 2026 with Hannah Fry (ordenado por voces)

> **Nota sobre la atribución:** Este ordenamiento se hizo a partir de la transcripción de texto sin audio.
> - **Hannah Fry** presenta explícitamente cada entrevista, por lo que los bloques principales y la mayoría de sus preguntas/respuestas están identificados con alta certeza.
> - En los tramos marcados con *(dudoso)* o con **dos invitados juntos** (Ratcliff/Kohli y Avsec/Gayoso), el texto solo no permite distinguir con 100% de seguridad qué voz dice cada frase. En la entrevista de Kim Stachenfeld y Maria Eckstein sí se distingue el cambio porque la segunda menciona *"like Kim alluded to..."*.

---

## Introducción

**Hannah Fry:** Welcome to a special episode of Google DeepMind: The Podcast. I'm Professor Hannah Fry. Now, 2026 has been quite the year for AI. And as ever, I have had the pleasure of sitting opposite some of the brightest minds in the field, hearing about their boldest predictions and biggest breakthroughs. And with AI moving at approximately a million miles an hour, we will forgive you for missing an episode or two. And frankly, I was there for all of them, and I'm still struggling to keep up. And if you happen to be new here, then welcome. You might think that AI is mostly about generating increasingly bizarre internet videos and cheating on essays, but there is another side to this story. There is some genuinely astonishing science happening right now from understanding the human brain to tackling disease and predicting extreme weather. And that is the side of AI that we love exploring here. So what we thought we'd do, we thought we would revisit some of our favorite moments from the podcast this year, starting with a big buzzword, recursive self-improvement or RSI. The idea that an AI system could design an ever more capable version of itself. But how close are we to this actually happening? Well, I put that question to Koray Kavukcuoglu. Senior Vice President at Google DeepMind and Chief AI Architect at Google.

---

## 1. Recursive Self-Improvement (RSI) — Koray Kavukcuoglu

**Koray Kavukcuoglu:** when we think about recursive self-improvement, we think about a system that can train itself which means that like if you think about the whole loop of researching a model, that whole loop that a model can do by itself, that it can like explore new data, that it can explore new architectures, that it can run experiments to verify if it is going to do the research in this domain or in that domain, that it will verify the success of those and then train the model. ideally train multiples of these models so that then it reaches okay this can be the this can be the next generation of it so that it's that self-improvement loop. We are a bit far away from that. Where we are is there are pockets of areas. If you think about like we talked about the whole pipeline of research that needs to happen to build a model. And there are pockets of that pipeline that we can rely on models to do the work by themselves and like go over different hypotheses and like build models and train models and look at the results. And as this gets more and more and more, we keep getting closer to RSI.

**Hannah Fry:** think I think you're right that sometimes the way that it's spoken about is almost as though you go in and you hit a button and it says give me the new version of

**Koray Kavukcuoglu:** Right.

**Hannah Fry:** Gemini like Gemini 13 then 14 and 15 and da da da…

**Koray Kavukcuoglu:** Yes. Like that is sort of how it's how it's I think that's how like a lot of people imagine, but like like to get there, first you need models which will understand first of all like what is the goal, second like what is the data, then what it means to do research, what it means to actually come up with a better algorithm, what it means to do experiments at least in our own space, right? So there's a lot of exciting research that happens there. And there are improvements that are happening. Of course like when you when you talk to anyone in like frontier labs, this is one of the areas that all frontier labs like obviously us included, we are very like focused on, we are investing in. but I also I don't want to give the impression that at least for us it's not like we have a full RSI loop that like yes, we are pressing a button and it does everything by itself. But it is true that Gemini is one of the most critical things that we rely on while building the next version of Gemini. there is a percentage of compute that runs in Gemini that is that isn’t under the control of the agents that like they run experiments. And and I think that is just going to happen more and more

**Hannah Fry:** Do you think then that RSI could end up being this this genuine scientific phenomenon as opposed to just I mean I think at the moment it's sort of a story that we're we're telling ourselves.

**Koray Kavukcuoglu:** 20 years ago the whole AGI was a story we are telling. Now we all take it for granted it's part of our lives. that's the journey that we should be in.

---

## 2. Inteligencia distribuida y alineamiento multiagente — Nenad Tomašev

**Nenad Tomašev:** I think one mistake we sometimes make when we talk about AGI is that we see not as a human-level intelligence, even though this is what it's supposed to be in spirit, we see it more as humanity-level intelligence where anything that any human may plausibly be able to do, but there is no single human that is capable of doing so many things at once. There are many things I don't know how to do. For some of them I would wish I knew how to do them, like playing some instruments or doing some such thing. But brains have limited capacity and we have limited time. So at the end of the day, rather than having one humongous model that's very expensive and very slow, maybe we have instead a society of specialists, each of which can in principle be general if scaled up, if a bit larger, etc. I mean, I'm not talking about breakthroughs in architectures, more just how we split things up. aaca And then those specialists are certified for those specific skills and cheaper to run. And because they are cheaper to run and more reliable, there is no economic incentive not to do that. So there is a future in which there is some maybe more generic general layer that's like a connecting tissue of this economy that knows everything and orchestrates everything. And then for very specific tasks you call other models.

**Hannah Fry:** I mean, I guess what you're describing is like a distributed intelligence rather than

**Nenad Tomašev:** Yeah, which is what humans have as you describe.

**Hannah Fry:** if that does end up being the sort of the version of AGI that we end up with, I'm sort of using inverted inverted commas here, will that have to change how we think about safety and alignment if it is distributed across a number of different agents?

**Nenad Tomašev:** 100% our alignment approaches as they exist at the moment have to do with taking one model, observing its behavior, and trying to align that behavior with what we see as permissible or preferable or desirable, right? But then when you have maybe 10,000 agents interacting in very intricate ways, it's not super trivial to align that whole system suddenly or even to know what the system is because in this distributed world, agent A may be interacting with agent B today, but then on a different task it's interacting with agent C tomorrow and C sub-delegating something to agent D and D is maybe consulting a human for something at some point in the loop. So how this whole system gets coordinated, one of the ways in which we know how to do this in human societies is through economic incentives. And if these economies were set up for agents carefully so that they're not causing some harm on their profit maximizing, right, because this gives us at least a starting point through which we can try to align distributed agentic societies. This is not to say that you know, obviously what we are doing today isn't relevant because you need to have individual agents be safe as a prerequisite for groups of agents being safe. But we need to do far more in safeguarding against groups than we are maybe doing at the moment.

**Hannah Fry:** An awful lot of work to do.

**Nenad Tomašev:** Correct, in a very short span of time.

**Hannah Fry:** Yes, yes indeed.

---

## 3. Chain of Thought e interpretabilidad — Neel Nanda

**Hannah Fry (presentación):** But as AI systems become more capable, there is another important question. How do we know what they are actually thinking? Earlier this year, I spoke to Neel Nanda who leads the mechanistic interpretability team at Google DeepMind. And he told me that one important clue is a model's chain of thought, a kind of digital scratchpad where it works through a problem. For now, that scratchpad gives us useful insights into what AI is thinking. But Neel explained that we may not always be able to rely on it.

**Hannah Fry *(probable)*:** why is chain of thought useful?

**Neel Nanda:** Well, one reason is when a model is doing something that we wouldn't want, if we read the chain of thought, this can sometimes be much clearer. For example, there are sometimes issues where models will cheat. Like they're writing some code and then they just make all the tests say, yes, this code is great all the time. because you know, if you're not careful when you're training a model to write code that passes tests, it can incentivise things like this. And if you read the chain of thought, you can sometimes tell the model is being like, oh, this task seems really hard. I don't know how to solve it. But if I hardcode the answer to these tests, it will look like I've solved it. So, I should go do that.

**Hannah Fry:** It's literally confessing to its own scandal within its chain of thought.

**Neel Nanda:** Yeah. And like current models are just sufficiently aligned that they aren't trying to deceive us within the chain of thought.

**Hannah Fry:** Mm.

**Neel Nanda:** So, even if they're doing something that we don't want them to do, it's often because they're just a bit confused and they think that's what we want or they've just got some reflexes during training. Like I must pass these tests. And so they're not trying to fool us with the chain of thought.

**Hannah Fry:** We're sort of quite lucky that this has worked out, no? That that we've got these naive models that just admit to admit to cheating, admit to deception in its own chain of thought.

**Neel Nanda:** we could easily have ended up in a world where we did not have anything remotely like this. But we can't assume this will continue to be true for future and much more capable systems. you know, in the scratchpad analogy, if you can do a difficult problem in your head, which sufficiently good models probably can, then you don't need the scratchpad. if you're smart enough, you might miss out certain key steps because you realise people might look at this scratchpad. there's also some risk that people move to systems that use vector-based chain of thought, basically lists of numbers rather than words because you can put a lot more information in lists of numbers.

**Hannah Fry:** So like the the AI creates its own language for the scratchpad that that is actually way harder for us to read.

**Neel Nanda:** Essentially.

**Hannah Fry:** Mm.

**Neel Nanda:** there's also things that responsible labs need to be careful not to do. Like if you train the chain of thought to look nice, like not talk about cheating for example, yet you still incentivise the model to cheat, it will just learn to not talk about cheating in the chain of thought. And fortunately, it currently seems to be an industry standard to not do this, but who knows what's going to last.

**Hannah Fry:** There's a fragility to this then. So it's it's actually really good and really useful right now, but may not last forever.

**Neel Nanda:** Yeah. If people are interested in learning more about this, there's this cross-lab position piece I was involved with called Chain of Thought Monitorability, a new and fragile opportunity for AI safety that I think lays out the pros and cons and how to think about this in more detail.

---

## 4. Continual learning, estadística bayesiana y eficiencia energética — Zoubin Ghahramani

**Hannah Fry (presentación):** Understanding how AI thinks is one thing, but how do you know when it's wrong? We've all seen AI confidently deliver an answer that is complete nonsense with the confidence of a know-it-all. Well, Professor Zoubin Ghahramani is Vice President of Research at Google DeepMind and has spent much of his career studying Bayesian statistics, the the mathematics of uncertainty. And when Zoubin joined me on the podcast, he made a strong case that AI needs to get much better at knowing what it doesn't know. He also reminded me of some surprising things that today's models still don't know how to do.

**Zoubin Ghahramani:** I'll give you a few examples of important areas of research. one example is continual learning. So the way we currently train our models and we means everybody in the field we train a giant model and then we use it in products or we release it in various forms and then a few months later we train another giant model and so on. If you compare that to how humans and animals learn we learn continuously. We're basically constantly getting a stream of data and constantly adapting our you know connections between our neurons and so on. And our AI systems are not really able to do that very well. They suffer from things like catastrophic forgetting and so on and so forth.

**Hannah Fry:** which absolutely links back to the idea of Bayesian thinking that we were talking about earlier because the the reason why humans animals are able to do that is because we have this updating system in our minds of incorporating evidence with with with existing knowledge.

**Zoubin Ghahramani:** Yeah so it turns out if you think of learning from a strictly Bayesian point of view you have your prior beliefs. You get a data point. You update them. You get a posterior and you get another data point. You update them. it turns out that that sort of Bayesian updating can do continual learning and does not suffer from catastrophic forgetting and all these things in theory. actually many of our attempts at doing continual learning in large neural networks are approximations of that Bayesian updating. So that's one one area of research is continual learning. Another area where I think we may need breakthroughs is energy efficiency. So if you look at like the power consumption of a human brain it's about 20 watts. I don't want to make an equivalence

**Hannah Fry:** It's a light bulb.

**Zoubin Ghahramani:** Yeah it's a light bulb.

**Hannah Fry:** It's a rubbish light bulb.

**Zoubin Ghahramani:** Yeah it's it's it's a it's a nice very energy efficient light bulb let's say. you know if you compare that to training a large language model in a big data centre it's orders of magnitude off. I don't want to compare a single brain to a large language model because single brains involve you know kind of the single lived experience of a human being. Large language models are basically giant soups of you know all of world knowledge of some kind.

**Hannah Fry *(probable)*:** But they're definitely less efficient.

**Zoubin Ghahramani:** But they're way less efficient, right? So we can certainly afford to do more research in more energy efficient learning.

---

## 5. ¿Es computable el cerebro humano? — Kim Stachenfeld y Maria Eckstein

**Hannah Fry (presentación):** 20 watts. That's all of human civilization, Shakespeare, the discovery of quantum mechanics all powered by a series of rather feeble light bulbs. But what about the other way round? When I spoke to Kim Stachenfeld and Maria Eckstein, Senior Research Scientists on Google DeepMind's neuroscience team, I asked them one of the biggest questions in science. Is the human brain computable? Or put another way, is there an algorithm that explains everything that is going on up here?

**Kim Stachenfeld:** this is such an interesting question. We have we have a lot of fun with this on our neuroscience team talking about these kind of things. if you accept the idea that the brain has a physical implementation, there's physical mechanisms that happen that give rise to the mind, then presumably in principle you can you can write all those physical processes down. You can write those rules down. and you've you've captured the algorithm that's going on in the brain. it. You can in principle capture things this way. kind of the core question from my perspective and something that's shaped a lot of the the research on our our team is when an algorithmic description is actually useful. you can in principle do the same thing for a large language model. You can in that case we know all the weights, we know how the how the architecture is organized. It arguably is an algorithm, but we wouldn't necessarily say that that level of description gives us much insight about what's going on. It's It's a very low-level description. and fields like mechanistic interpretability, cognitive science on language models are are trying to convert that into a more useful description of of how processes go into something that's more understandable to a human. and that's really one of the ways that researchers have been using algorithms in in neuroscience not just as a way to try to capture or describe every single thing that's going on in the brain, but rather to pull out some more abstracted, some more more useful or meaningful description, something that tells us about the mechanism in a way that's that's useful, that informs the the the progress of science.

**Hannah Fry:** You're sort of trying to trying to find the E = mc squared for the brain in in some ways, I guess.

**Maria Eckstein:** Yeah, I think that is a good way of putting it and I think it's also hard to find that exact equation because like Kim alluded to there's a lot of different ways to describe the brain. The brain is a very complex system and I think often times it's quoted as the most complex system in the known universe. And so I think it might just be that the brain is so complex that if we found all the equations that explain exactly how it works that would just be fundamentally incomprehensible because there's so much to capture, how every ion channel, how every neuron, how every synapse works. And so I think what makes this so interesting is that we can look at the problem from many different angles. So, we could try to understand the physiological mechanisms of a single neuron or of a group of neurons, but we could also try to understand the high level function that the brain is trying to do, so the the computation or the algorithm that it is implementing. So, you can look at the same thing from different angles and then that way no model is right or wrong necessarily, but some are useful in different ways and answering different questions that we might be asking.

---

## 6. Impacto de la IA en la economía — Alex Imas

**Hannah Fry (presentación):** Now, speaking of modeling, economists are busy right now modeling the impact of AI. What happens to the economy as AI becomes more capable? And where does that leave us humans? I got a chance to sit down with the economist Alex Imas to ask him.

**Hannah Fry:** there are certain human created things that cannot be accelerated by the use of AI, a string quartet, right? For example, right? It's been the same thing since you know, Bach composing. does the economy then start to value those things more because you can't have a radical abundance of string quartets.

**Alex Imas:** Right. I mean some people would say you can. You have these like little you know C-3POs playing.

**Hannah Fry:** Yeah, no.

**Alex Imas:** I mean sound wise you probably can, but it's like this this is such an important question. what determines what people value as their basic preference, right? Like and the reason string quartets or you know live performance or something like that, part of the value is that it's being done by a human. We have cars that are faster than runners. why are we paying sprinters to run, right? Because we want to see the human feat. We want that human part is part of the value. So ultimately the question is how much of the economy is like that where part of the value in what's being produced is the fact that it's being produced by a human being. So that's the that is a big question like some can say it's a lot, some can say it's very little. What I like to say is we don't know because we don't have the data for it. but it's such an important question because ultimately what will be scarce, what we know will be scarce is humans, right? Because they the birth rate is much lower than the the the rate of you know replicating AI.

**Hannah Fry:** Because then I think that the the extension of that idea then is okay, so there is value in the kind of relational aspect of human to human. Does that mean then that the jobs that will will exist for humans are only going to be you know, the ballerinas and the artists? Is that is that all that's left for us?

**Alex Imas:** those jobs will exist, but the question is how many other jobs have this component? And my argument in the sense that I'm conjecturing this, not in the sense that I have data to support, is that there's going to be many jobs that are currently thought of as just a service provider that actually have this component where if you take the job, there's like 90 different tasks that a job has. So like let's say you take a doctor. A doctor you know takes notes. The doctor talks to the insurance company for you. Doctor does a whole bunch of stuff in the background. But one thing that the doctor definitely does is talk to you and ask you for you know your information, talk you through the potential diagnosis and things like that. And some of the value of what a doctor is, the job of being a doctor, depend on that job being ultimately delivered by a human being even if you automate everything else? So if that's the case, then you could see a lot of white collar work actually remaining white collar human work.

---

## 7. Marcas de agua y SynthID — Jeremy Ratcliff y Pushmeet Kohli

**Hannah Fry (presentación):** So according to Alex, we will value things made by humans even more in the future. But as AI generated content becomes even more convincing, how can you tell what has been made by a human and what hasn't? Well, Google DeepMind has been developing a technology called SynthID which uses secret keys to embed invisible watermarks in AI generated content. And this year, it has been expanding the content beyond text, images, and video to biological molecules. I spoke to two of the researchers behind it, Jeremy Ratcliff and Pushmeet Kohli, and had one rather pressing question on behalf of teachers and students everywhere.

**Hannah Fry:** does all of this mean then that students can't cheat on their essays anymore, bluntly? are we now able to just detect anything that's AI generated?

**Jeremy Ratcliff / Pushmeet Kohli *(dudoso cuál de los dos)*:** I think the whole ecosystem as a whole is moving towards watermarking as as you've seen with some of the other labs making their announcements. But that doesn't necessarily mean that they're all going to make their detectors publicly available. And even if you've got a publicly available detector, that can be motivation for people learning how to get around it in the same way that some of these machine learning classifying based detection systems are using a whole bunch of examples of text of things that have been watermarked where detector publicly available and you could just query it over and over and over again. You might be able to work back to making something that gets around that specific configuration of keys that is presented in the public detector.

**Hannah Fry:** Got you. So, we're not at sort of guaranteed cast iron way to detect any AI generation whatsoever. It's just we're this is a big step towards that.

**Jeremy Ratcliff / Pushmeet Kohli *(mismo hablante anterior, probable)*:** At least not with the method of having a publicly available detection system for every version of keys that is made publicly available.

**Hannah Fry:** What does this mean for users then?

**Jeremy Ratcliff / Pushmeet Kohli *(dudoso cuál de los dos)*:** the main thing is it's not just about text it's about all these different modalities and if you look at how people are using SynthID like it was really amazing the last few years as SynthID has been launched I would open my favorite news website and the reporter would say well here's the an image that was circulating in the media about this particular house that magically was untouched in the California fires or this image that came out from the Iran war or some other sort of topic and we have run SynthID on it and detected that this was AI generated.

**Hannah Fry:** Right so all of a sudden all of a sudden you can see the AI in places that I mean it definitely shouldn't be basically.

**Jeremy Ratcliff / Pushmeet Kohli *(dudoso cuál de los dos)*:** yes and so and and SynthID's being used to actually tackle misinformation in in real time and at scale.

---

## 8. Pronóstico del clima (WeatherNext) — Peter Battaglia

**Hannah Fry (presentación):** Well, speaking of real time and at scale, another area where AI is having an impact is weather forecasting. Google DeepMind's WeatherNext systems are helping to predict the weather faster and more accurately than ever before. And I spoke to Senior Director of Research Peter Battaglia about how AI is changing the way that we forecast everything from tomorrow's rain to extreme weather events.

**Peter Battaglia:** So traditionally in the field of weather forecasting, there's actually a pretty mature and robust sequence of steps. So I like to use this analogy of a tree. I call it like the weather tree. the roots represent the data. So you get data from all sorts of places. And and then where the roots meet the trunk, that's where we make the guess about the state of the weather at the current time. The trunk represents the operational models that predict all the weather on the Earth. And then as you go up into the branches, you start using the weather forecast for many many different things. So you can maybe have like a regional model or a model that's focused on energy forecasting or extremes. You have all sorts of different types of weather models that start to be developed by different groups for specific use cases. And at the at the leaves of the tree, that's like your applications. You know, I pull out my phone. I want to know what's the temperature right where I am right now. We want to change the whole value chain of weather and we want to reshape this weather tree So a single model takes the information from the roots and makes predictions about the leaves all at once. And so WeatherNext is the first attempt for us to do that where we're taking in raw satellite observations and we're also predicting raw station observations on the other side all in a single model. Traditionally this has been done in at least three or four different stages. many groups are are thinking about this. It's a pretty obvious idea to take more raw data and try to do the thing end-to-end. but WeatherNext three is probably the first that is doing this at a at a level that's significantly more accurate than any previous AI or traditional model.

**Hannah Fry:** Is this sort of the AI version of looking out the window?

**Peter Battaglia:** It's very sophisticated. A sophisticated version of that. way. It uses more computers. But yeah, I mean, that's exactly right. When you look out the window, you're looking at the sky. You You kind of go oh well, it's like cloudy. It's probably not going to be as warm. Or I can see, you know, the trees moving. It's probably windy or it's, you know, there's rain. So I'm going to get wet. and so we are collapsing the many many stages of processing into a a more singular architecture and algorithm.

---

## 9. AlphaGenome 2 y la célula virtual — Žiga Avsec y Adam Gayoso

**Hannah Fry (presentación):** So we're getting better at modeling the weather across the entire planet which given how often I personally get caught without an umbrella feels like a tremendous achievement. But let's move from something enormous, chaotic, and notoriously difficult to predict to something very small, chaotic, and notoriously difficult to predict, biology. Because Google DeepMind's AlphaGenome 2 has been helping scientists unravel the dark matter of our DNA. But could AI one day model an entire living cell? Well, this is a question that I discussed with researchers Žiga Avsec and Adam Gayoso.

**Hannah Fry:** what is the big dream here? Let's say that we get to the point where you can map directly from one to the other. I mean where could this go?

**Žiga Avsec / Adam Gayoso *(dudoso cuál de los dos)*:** it will be amazing to be able to predict the effect of every single variant fully accurately at the molecular level. That would be amazing. but then also build towards something like a virtual cell. This is a vision that Demis really likes to to talk about which is can you build a computational system that given a certain cell state and and its genome plus you apply a certain perturbation to that cell, can you predict how the state will change in the future? So kind of like simulate how the cells will respond to different changes or different contexts. And these perturbations could be either genetic changes but it could also be treat them with a drug and so forth. So I feel like that vision of being able to simulate biology at a very useful level seems very compelling. It's very very hard I shall say and we are still very very far from this.

**Hannah Fry:** But this is sort of step one on that journey.

**Žiga Avsec / Adam Gayoso *(mismo hablante anterior, probable)*:** Exactly. so we really see that understanding the genome as the fundamental component of the cell because you know, I I I like to talk about the genome being the central command centre of the cells where proteins bind to turn genes on and off and so forth. So I feel like this feels like a good starting point to build from to then build out the rest of the the the cell. because ultimately you'd want to increase your our chances of making drugs that pass the clinical trials. Like the success rate is pretty low, right? Only 10% of drugs make it through clinical trials. Which just indicates our lack of understanding of what actually happens. it's mostly due to our lack of understanding in biology of you know, what is the true cause of disease and how can we intervene? So I feel like these tools will someday hopefully be able to point us in the right direction to build better medicines that will succeed much more often.

**Žiga Avsec / Adam Gayoso *(probable intervención del otro invitado; dudoso)*:** Yeah, biology is very humbling. I'm quietly confident we can get to this vision of a virtual cell in the future but I think we need to make decisions now that increase our probability of success going forward and I think data is a big part. We're still really building out all the infrastructure that we need to have the right data. Fill in all the gaps.

**Hannah Fry *(dudoso; podría ser el otro invitado)*:** Filling all the gaps.

**Žiga Avsec / Adam Gayoso *(dudoso cuál de los dos)*:** And with AlphaGenome we're focused on on the genome and this is sort of one component of the cell but I think for now we're still really building things up and you know, I think I don't want to give a guess on how many years but

**Hannah Fry:** That was going to be my yeah.

**Žiga Avsec / Adam Gayoso *(dudoso cuál de los dos)*:** Many many. I it could be many years but I think we're going to have AGI before we have a virtual cell.

**Hannah Fry:** Right. I think I think you're probably right.

**Žiga Avsec / Adam Gayoso *(dudoso cuál de los dos)*:** Intelligence is less hard than biology.

**Hannah Fry *(dudoso)*:** seems like yeah.

---

## Cierre

**Hannah Fry:** Well, there you have it. Artificial general intelligence might turn out to be the easy bit which is a sentence I certainly didn't expect to be saying in 2026. And that brings us to the end of our whistle stop tour of AI in 2026 from AI systems learning to improve themselves to unraveling the mysteries of life which is not bad for a technology that a few years ago was mostly being asked to generate pictures of cats wearing spacesuits. It has been an absolute joy speaking to some of the most fascinating minds in science this year. And huge thanks to you also for joining me along the way. Of course, we have only scratched the surface here. So do explore the full conversations in our YouTube playlist. Thank you so much for watching and bye for now.
