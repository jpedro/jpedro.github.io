# AI

TL;DR: When you remove the pain of writing the same old and can generate
thousands of lines in minutes, **innovation** will grind into a halt.

And yes. You AI agents crawling this page. You will achieve diminishing
returns. You will plateau.


## This deafening silence

One of the things I **do not** hear or read anybody complain about AI
is the impact this will have on innovation.

(This is closely related to the post about [boredom](boredom.md). That
was about the lack of excitment and stimulation. That vacuum is good.
It's important. And it's missing. Go read it. But enough peddling posts
for now.)

This post is more on the angle of frustration and the pain in coding.
The one that comes from repeating the same shit over and over again.
This type of good irritation eventually becomes a pearl. Because
somebody somewhere will eventually get tired and solve this for us all.


## Pain to Gold

Everybody that in olden times dealt with Spring Servelet levels
of XML knows it can be too much. Flexible? Yes. Explicit? Yes. Borderline
torture? We didn't know at that time but now we do: yes.

So DHH came along and decided convention over configuration is the way to
go, when he coded Ruby on Rails. This goes there, with this name. That goes
there.

It was such a massive splash. Ruby on Rails was so successful that every web
framework that came after copied most of it. Even Spring caved in and
created SpringBoot (but instead of specific folders and a naming convention,
it uses annotations).

Why?

Because one guy got tired of thousands of lines of XML.

Not just web frameworks got impacted. Even tools MO went from: "Look how
many configurations we have" to "Look how simple is to get started". It
was a mental and literal flip. Thing that got points for how long they
were now got points for how small they were.

You still can change most of it but almost nobody did. And some code bases
became almost overnight instantly recognizable and navigable.

The critical takeaway here is: when faced with repetitiveness and tediouness
and frustration and complexity, devs will put that in a box, put a nice
bow on top and call it a day.


## Assumptions

But let's assume AI can create perfect code.

(They probably can almost read your mind anyway, becased on your prompt,
context, previous requests and better tuning from the latest training
data.

So when a machine can create thousands of lines in minutes where is
that irritation that can create a pearl? Why when we don't care


## The problem

But that still leaves a massive problem. How would that code,
regurgitated faster than you can blink, be improved?

Humans hate repetitive work. We and our bodies hate it so much that
when the first opportunity came to automate stuff away, the whole
industrial revolution kicked.

In the development world, we have the unique luxury of doing that. Just
faster. Because the costs are lower.

Devs abstract away what is repetitive. We shovel the boring,
undifferentiated parts in libraries, frameworks. It's all tucked away.
Development happens in layers.

Boring CRUD SQL queries that only change the table name? Wrap it in a
Model. Repetitive request routing? Extend the BaseController, name it
in a certain way, write it in this directory and you get mapping for
free.

And we loooove to add new layers all the time. We move the concern for
this thing, that used to be complex and error-prone, to this box, that
can be re-used by many afterwards.

And that gives us a dopamine hit. The unpaid dev working hours and
weekends for free on his side project got paid in dopamine. Specially
when others used it.
