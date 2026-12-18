---
layout: post
title: Strange Times to be a Mathematician.
mathjax: true
---
 <script src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML" type="text/javascript"></script>
 
 
 
# An Existential Dilemma
 
> "It is a melancholy experience for a professional mathematician to find himself writing about mathematics. The function of a mathematician is to do something, to prove new theorems, to add to mathematics, and not to talk about what he or other mathematicians have done. Statesmen despise publicists, painters despise art-critics, and physiologists, physicists, or mathematicians have usually similar feelings; there is no scorn more profound, or on the whole more justifiable, than that of the men who make for the men who explain. Exposition, criticism, appreciation, is work for second-rate minds." "_A Mathematician's Apology_", G.H. Hardy, 1940
 
I pulled my old copy of "A mathematician's aplology" off of the shelf, thinking "Hey, I bet Hardy would have something to say about an AI proving the Riemann Hypothesis!".  I opened the book, and decided that typing the quote would be boring.  Instead, I snapped a photo of page 61, and fed it to my AI Assistent, Claude (or rather, the new Claude Duet).  Almost instantly, the typed quote was ready to paste into this post.  Claude lives on my phone, and can also get data almost instantly to the parts of my compter that I give it access to.


I realized that I had forgotten how to lay two images side by side in a markdown file, so I asked Claude to write the code for me.

<p style="display:flex; gap:10px;">
<img src="{{ site.baseurl }}/images/text.jpeg" alt="Page from A Mathematician's Apology" style="width:50%;">
<img src="{{ site.baseurl }}/images/Hardy.jpeg" alt="G. H. Hardy" style="width:50%;">
</p>


I didn't have to think at all.  Instead I can think about AI solving the biggest problems of the time.  

As Hardy says in his book, Mathematician's don't like to think about the applications of their work, they don't like to explain "Why".  Pure Mathematics is supposed to be about research for research's sake.  We do mathematics not to invent, but to discover and understand.

As my loyal readers know, I started my mathematics career in Algebraic Number Theory - the purest type of pure math (in my opinion of course.)  Hardy also worked in Number Theory, which is why I bought this used copy of the book.  But even in Hardy's time, math was being used and applied.  Even while Hardy congratualted Einstein for his devotion for pure research that had no underlying utility, the Manhattan project was just two years away, giving the world the atomic bomb.  

All this to say: I don't knwo how to feel about this yet, and I'm not sure what the future will hold for mathematics.
 
 
# AI and me
I have a reputation as a sceptic, but I can't resist the siren song of a seemingly limitless tool that is mine for around $300 a year.  Again, loyal readers knwo I've devoted way too much time to systems to move exams into D2L, using randomness.  I directed Claude to my blog postes, and [Github Repo](https://github.com/amygoldlist/D2L_exams), and asked it to turn a pdf into a D2L question library.  And it did.  Was the spacing perfect? No, but close.  Were the hints too direct?  Yes, but easy enough to delete.  I thought about writing it up, but realized I didn't need to.  Anyone can ask their AI assistant to create an exam through their LMS of choice.  



# To a hammer, everything looks like a nail.
Is is odd that all the examples I've given so far are data format conversion?  As part of my work with our School AI enablement committee, I've been attending AI "Show and Shares" where my colleagues demo how they are using AI in the classroom.  Last time, a Project Management instructor explained how he used it as a project manager.  An economist demoed an applet game which students could use to explore Elasticity of Demand.  The people who are using it well are not doing tasks that are completely new to them, they are using it to make their own areas "more".

I guess that's why it was inevitable that AI would start to look at number theory problems - mathematicians have to math.  I have heard of one mathematician who asked ChatGPT to look at their own published papers, and take a crack at the open problems listed at the end.  It solved them all.  I imagine that the researcher was faced with all of the answers and thoguht, "Do I publish?  How can I?".  Presumably, this is happening all over.

Could Claude write these blog posts?  Probably.  Could Claude go through my history and explain the distribution of edge pieces in a puzzle, or how to count the stitches in a washcloth?  Again, it could.

But I don't want to let an AI write for me!  I'm not ready to give up on the human touch.  Not yet, at least.

 
# What I've been working on
Course prep has been wild this year.  Here's an activity that I normally do as in class group work, translated into an interactive lab:
 
 
 [Chain Rule Lab](https://amygoldlist.github.io/Lab3_Chain_Rule.html#1)
 
 
 Is it perfect?  No, it isn't.  Sadly, the Calculus class I was scheduled to teach has been cancelled, so I've stopped working on making my labs beautiful.  But Claude has been doing a lot of the things I normally do, only better.  My Business math class has an expanded (And free!) hoemwork system that I'm piloting in January.  My data wrangling class has all sorts of new fake sensitive data for my students to practice anonymizing.  
 
 
 # Meanwhile....
 
 * Remember when I wrote about [Why LLMs are less creative](https://amygoldlist.github.io/2026-06-24-Bootstraps/)?  Looks like I was on to something - here's a much more scientific writeup in [Nature](https://www.nature.com/articles/s42256-026-01345-2).  That's basically what I said, right? 
 
 >"..such systems exhibit semantic collapse, manifest by _systematic convergence_ in semantic representations despite apparent lexical variation, with no retraining or weight updates. The pattern holds across model families and over 200 to 1,000 rounds. The 13 intervention implementations tested, spanning decoding parameters, prompt design, agent composition, activation engineering and reinforcement learning, _did not reliably restore semantic diversity_. Mechanistic analyses suggest that semantic collapse is not solely attributable to the alignment or conformity biases examined here but _is consistent with intrinsic properties of autoregressive generation_." (Text from the Nature article by Kong et al., emphasis mine)
 
 
 

 
 