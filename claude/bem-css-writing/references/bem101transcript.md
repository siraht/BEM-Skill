# BEM 101 Transcript

Video ID: tha_ynmZRaA
Language: en (auto-generated: True)

When using this transcript, please include a reference link: https://summynews.com/?v=tha_ynmZRaA

---

what's up everybody welcome back to the
channel today's training is one of those
trainings that is going to fundamentally
change how you build websites it's very
powerful very important content but
here's the thing it's not fancy content
it's not flashy content and i liken this
to jiu jitsu i've been doing jiu jitsu
10 plus years pretty much everybody
that's been doing it a long time knows
what separates the black belts from
everybody else is the black belts
understand the underlying principles and
the fundamentals better than anybody
else that's around them right or anybody
below them let's say
and so i want you to kind of think of
web development as the same way it's fun
to go on youtube and watch a bunch of
flashy stuff and learn about the latest
and greatest animations and the coolest
stuff and and try to implement that into
websites but if you don't have the
fundamentals and you don't have a solid
grasp of the underlying principles you
end up building sites that are absolute
chaos and they may look okay like when
you pull up the website in a browser the
site may look good if everybody might
say wow that's a really great site but
when somebody peeks at the underlying
architecture of the website they start
to see wow this thing is actually a
disaster and this is a big problem
because we need to be building websites
that are scalable and maintainable right
and organized and clean and efficient
and if you don't understand the
underlying principles you're just
styling things throwing classes here
throwing classes there styling at id
levels doing all this stuff randomly
and cool right that you saw on
youtube it creates a massive problem
what happens is and i call this the
three-month rule or the six-month rule
sometimes there's a two-week rule but
here's what happens right you build a
website you launch it
live whatever it looks great then you go
on you build another side another side
another side and then it comes time to
go back to that original site the
client's ready to add more things to it
to iterate to change a few things and
you realize wow i i don't know what
these classes were for i don't know what
they do i don't know what they control i
don't know if i'm going to break
something by changing this or you end up
with like
a massive workload because you've got to
do a lot of stuff manually you didn't
build any components that are reusable
you don't have the the proper class
structure in place you're doing a lot of
manual work when you really shouldn't
need to be
and if you work in teams this problem
just compounds the whole team is like
this and then sites become basically
unmanageable and you have to do a lot of
extra styling add a lot of bloat you
have to do workarounds it's an absolute
nightmare and nobody wants to work on
these projects
in this training today i'm going to help
you avoid all of that i'm going to teach
you a system for styling a system for
class organization and naming and that
system is called bem bem it stands for
block element modifier but what you have
to do is mentally prepare yourself to
say today
i'm going to work on mastering some
fundamentals today i'm not going to
worry about flashy fancy stuff i'm going
to focus on core principles and that is
going to move you leaps and bounds
forward from where you are now so let's
go ahead and get into the training here
so this is called bim 101 how to make
web styling organized and scalable
and i i put a little paragraph here in
layman's terms better said this way how
to build sites that won't make you want
to jump off a bridge when it's time to
maintain them or build upon them this
training is all about making your life
easier and i want to challenge you that
instead of trying to
trying to place your name on like oh i
do fancy stuff flashy stuff i know how
to do all this complicated stuff
make a name for yourself in terms of
saying like i build efficient clean
websites that are scalable and and
maintainable and that aren't a nightmare
that don't make people want to jump off
a bridge when when they go to uh iterate
or or build upon them so we're going to
talk about why bim like why are we using
bim versus you know any other framework
or system or whatever what's wrong with
the old way i'm going to show you i
pulled up three code pins these are
random code pins by three different
developers we're gonna just inspect the
structure of what they've built and
we're going to talk about it and we're
going to see what the pitfalls are we're
going to see why
these methods that they're using
are hugely problematic
and then what we're going to do is we're
going to build this actual uh three
column grid with these cards and we're
gonna use bim and i've used bim in
tutorials before you've probably seen me
use it but i've never done a dedicated
video on it so this is the dedicated bim
101 video and like i said this is a game
changer it's absolutely going to
fundamentally change how you build
websites going forward and you're going
to love it like it's not flashy it's not
fancy but you are absolutely going to
love it it's going to be one of those
trainings that you mark down and save
and say this is one of the trainings
that really changed my development all
right
okay so first things first let's let's
talk about the why let's go down the
entire list of y and then we're going to
take a look at these cards right here
and then we're going to build something
we're going to look at these other dev
cards we're going to we're going to
cover a lot in this in this tutorial
so why bim first of all organization
your classes your class names your
styling it's going to become insanely
organized and organization in a massive
website project right you're putting 35
40 50 hours in some cases into these
website projects at the end of the day
you want to say wow all right this site
looks great but underneath it all it's
clean it's efficient it's organized it's
understandable it's scalable it's
maintainable that is that is a real win
building a pretty site that's that's
none of those things is not a win that's
a huge fail that's a huge
let me let me say that again that's a
huge fail you've got to build
maintainable scalable websites so
organization is absolutely critical
scalability which you're gonna see as we
get into the actual details of this
stuff what that means semantic accuracy
and readability you'll see exactly what
that means as we get into this but your
classes you should be able to read the
class names and know exactly
what that class does and what it's
targeting without needing any comments
or documentation of any sort it should
be absolutely obvious
class name collisions we're gonna avoid
naturally class name collisions i'll
show you what those are and why they're
hugely problematic this happens on more
builds than you think and it creates a
lot of code bloat and a lot of
workarounds that just should not be
necessary
bim is easier to write so when you
actually have to go into a style sheet
and write a little bit of css bim makes
it so much easier to write it's easier
to debug because of the organization and
the semantic accuracy and readability
and the lack of class name collisions
that makes debugging very very easy it's
easier to modify components with bem
you can avoid specificity issues because
bim is a very flat code structure
so some of these things are very
technical and we're not going to get too
far in because this is bim 101 but i
just want you to know there's a long
list of benefits besides what you might
see as the obvious things
we're going to have faster rendering
you know this is a little bit debatable
but on larger sites i think it does
start to matter but browsers read left
to right right and so when you add a lot
of specificity to your selectors which
you have to do in traditional css
modeling
the browser has to read those long
strings and then the details right
whereas bim is extremely flat there's
not a lot of specificity so it just goes
top down and the browser can render
faster and then there's self-documenting
code right if you're using a lot of
random class names and all this stuff
you have to put a lot of comments in and
not everybody does which makes the
problem even worse but you have to put a
lot of comments in to explain why you
did something or what controls what
whereas bim is self-documenting code
because of the naming structure it's so
semantically accurate and readable that
you don't need any additional
documentation beyond it it documents
itself as you write the code
okay so that's kind of the list of why
bim now what i want to do is i want to
take a look at some examples of
other developers and how they've created
certain components
and um this is going to show you very
clearly i think where so many people go
wrong and i didn't just hand pick these
i didn't like look through a list of 100
and find like oh there's finally one
that wasn't done right no these are easy
to find this stuff happens every day all
day long across
like most websites i would say have this
problem
if you're not using a specific naming
convention like bim you're going to
absolutely come into these problems all
the time so let's go through and just
see if we can diagnose what's wrong and
why it's wrong not just like
as an opinion it's more like no
here's objectively why this causes major
issues in development
okay so here is our first card which by
the way aside from this line right here
which i think is a little svg issue
going on just pretend that line didn't
exist
objectively this is a good looking card
it's a really it's modern it's got you
know good colors it's got good fonts
whatever it looks fantastic but how
something looks
is separate from its underlying code
structure and so what we always have to
ask ourselves is is this scalable is it
maintainable or is this beautiful card
going to cause me nightmares right i
don't want these cards to cause me
nightmares i don't want anything on a
website to cause me nightmares and
unfortunately this is the type of card
that would absolutely cause nightmares
on a real build so let's take a look the
first thing is
it uses a class this entire card right
here
is a class called card and i want you to
remove yourself in these examples from
codepen for
for a minute and just pretend that these
components are used on an actual website
a 50 hour build has this card and ask
yourself this question
are there any other cards of course
there are cards in modern web design are
like all over the place they're used all
the time and so we have a semantically
um
devoid it's devoid of semantic meaning
right it we don't understand what kind
of card this is we don't know that it's
a
this is a bio card like a team member
card right but how would you know that
you're just seeing this uh contextually
like you know empty class called card
now we come down here that's the first
problem we come down here and we do see
that oh wow he's put card dash header so
the header that's related to the card
this seems like we're actually on a good
track other than the fact that card
doesn't mean anything so card header
that's good we come down here there's
card header after okay card header bar
so that's a bar inside the card probably
maybe i don't know what that would be it
doesn't give me a lot of semantic
accuracy but
at least it's associated with the card i
know it's part of the card
oh then we have this sr only i i don't
know what that is
um we have buttons that are inside the
card we're going to talk about buttons
in just a minute card header slanted
edge right this is obviously the slanted
edge so no problem there we're good we
come down and then we have card body
okay
oh no oh no here's where we really start
to run into major issues this just seems
like they started out with so much
promise and then they got lazy i that's
how i'm guessing happen because look at
this name there's just a class name name
all by itself
and i'm guessing that that's the
person's name but if you're looking at
the code you no longer know that this is
associated with this card right it's
just a random class called name now
here's a question for you what happens
if something else on the website is a
name and somebody else or even the same
person two weeks later because they
forgot they use the class name again
this is what we call class collision you
have now two classes being used on
separate components that are colliding
with each other and that's a major major
problem sometimes let's say that this
name is styled exactly the way on the
other component okay so you put the
class name on the other component which
is a different component that it's not
even a bio card let's say it's something
else
and you don't realize that there's a
class collision because the styling is
actually exactly the same the way that
you want it to be
but just because it's the way you want
it to be now
doesn't mean it's always going to be
that way and what you've effectively
done is you've locked that problem into
existence forever you can never now
escape that class collision problem
because as you build more of those other
components and more of these components
which both share the the class name
you realize when it's time to make a
change to one of them you can't change
any of them because if one change over
here breaks all of these things over
here and so you've effectively created a
a locked problem in this website and
this happens all the time and so the the
work around now is okay well we have to
separate this group of components over
here we have to give that name a brand
new class and we have to style it with
the new class which obviously causes a
lot of duplication issues code bloat
there's a lot of extra code for no
reason because you're fixing a problem
that should never have happened in the
first place but look at this this is not
the only issue take that problem and
multiply it many more times because we
now have a job title class that's
exactly the same way it's independent
from the card we have a bio class that's
on its own independent from the card
nobody knows that these things are
related to this card and if you have a
class collision issue with these you're
locking these problems into the website
build forever into eternity as well
social accounts image
social accounts a which is targeting a
link then we have a card footer and then
look at this once again we like we went
back for a minute into okay here's
something related to the card
and then we jumped immediately back into
just a random class name called stat
and
this is you can see the problems here
right okay so i'm going to move on to
the next example we have this movie card
because all the examples have a little
bit different things going on
again let me make the case you look at
the card on the front end that's a
beautiful card that's that's a really
great job with design and it's ux it's
all good but what is the underlying
development of this card looking like is
this card scalable maintainable or
is this yet another card that if i start
to use this throughout a website that's
going to cause me massive headaches
let's take a look so we go down and we
see
okay this one is actually improved
it's called movie card so there is
contextual meaning in the class name all
right so i know it's a movie card that's
fantastic
there's a random container here i don't
know what that that does maybe that's
the background maybe that's unrelated to
the card so maybe that's okay
oh no now we have a problem
hero
all right and and now you can see the
real problem with
semantically inaccurate or contextually
inaccurate class names or just random
class names
the class hero actually controls the
hero section of this card but hero
is a common term in development used in
other places like the hero of a website
is the uh under underneath the header
that intro section of the website
typically has you know a color that pops
or a background image or something like
that the very large h1 is going on in
the hero section you get it right you
know what a hero is so why are we using
a random hero class inside of a card
nobody knows if you came let's do the
three month rule or the six month rule
you come to this website to maintain it
or add to it even your own even if you
did this three months later i promise
you you are not gonna remember that you
called this thing the hero and you also
can't tell me with any confidence
whatsoever that you did not use the hero
class anywhere else on the website maybe
you didn't but maybe you did and if you
don't know
with a hundred percent confidence you
can't make changes to the styling
because you risk breaking something else
somewhere else and this is always a
problem when you use random semantically
inaccurate class names
that aren't linked to specific
components okay so we're going to come
down and we're going to see again cover
this is the cover right here but looking
at the code base you don't know that
this is linked to the movie card you you
don't know that this is any the cover of
what and and even worse
cover is used in many different
capacities in web development so it's it
not only does it not give us any idea
that this is related to movie card
in our mind it absolutely makes us think
this could be used any number of places
i cannot change the styling with any
confidence whatsoever because if that's
used anywhere else which it may very
well be because it's such a generic name
i could be breaking something else on
the website so you're automatically
having to avoid class collisions and
that causes code duplication and
bloating like we talked about same thing
here they've got a class called details
i mean come on now anything could have a
detail right any part of the website
could have a details so i can't with
confidence know that hey if i change
this padding it's only going to change
whatever the details are down here and i
don't even know this this may be the
details i'm not really sure
so we've got you know a random title one
i mean these are just class names that
here's a random likes
description i mean come on now anything
on a website can have a description
right so how do i know what this goes to
this is chaos this right here you can
look at the card all you want and say
that's a beautiful card they did a
really good job but
in reality
they failed this is a hundred percent
failure 100 failure i don't care what it
looks like i don't care how beautiful it
is it's a hundred percent failure
because it's not scalable and it's not
maintainable and that's what i'm talking
about right you can take people who can
make beautiful things fancy
but they can also make the website an
absolute disaster underneath and you if
you want to be a black belt right you've
got to be clean you've got to be
efficient you got to have a tight game
you got to understand the principles you
got to understand the philosophy okay
that's what makes that's what separates
a black belt from every everybody else
going back to the jujitsu analogy
okay so i think you get the point here
let's take a look at these profile cards
because these are even worse these are
even worse and again these look good i
mean the icons are a little big for my
taste there's
maybe some spacing uh improvements that
can be done here but still this is a
this is clean all right it's pretty
clean
the question is not how clean is it how
beautiful does it look on the front end
in the browser
for a developer for an agency for a
freelancer for a business client the
question is how scalable and
maintainable is this how easy is it to
iterate on how easy is it to add to
all right let's take a look
the class is snip
one five seven eight does that mean
anything to anybody
absolutely not it means nothing to
nobody okay we keep coming down and we
see all right we we're introducing a
brand new problem here and this is why i
use this example i liked this one
because it it does introduce this new
problem
so a lot of people
um instead of putting classes on
everything they style html elements this
is actually targeting an image inside of
snip 1578 but when you target html
elements you run into a very unique
problem and you can see that problem
here that this is instructing
every image inside of snip 1578 oops i
don't want to move that around
to look this way to have this styling
right here
well what happens if
one month later somebody decides now
this is a very tiny card whatever but
maybe it's a bigger card just expand
this in your mind somebody decides we
need to add another image to this card
this card needs to have two images
you're forced because of the way this is
structured
to ev every image is going to look
exactly the same you're not allowed to
have an image that looks different
unless you do extra work you have to now
put a new class on that new image and
style it separately and you're still
having somewhat of a conflicting you're
running into specificity issues at this
point right because you have conflicting
code you're telling all images to look a
certain way but then you're telling that
you're having to tell this new image to
actually look differently
so i avoid i think it's very smart to
decouple
styling html from css right don't target
actual html elements and you see it down
here again
snip 1578 h3 so we're styling the h3
a certain way but what if this needs to
be an h4 instead of an h3 so somebody
comes along and they say hey actually an
h3 doesn't make sense in the logical
flow of the headings on this website
these cards need to be h4s
okay so you change the cards to h4s
and
suddenly you realize you've lost all
your styling because the styling only
applies if this heading is an h3 but you
change it to an h4 now you've lost all
your styling so making a change in the
html
now requires you to go make a change in
the css that's double the workload right
you had one area that could be changed
now you have to go to a second area
because of the way this was structured
if this heading had a class like
heading for example that's not a good
one but let's just say it had the class
heading
you could go change the snip 1578
heading
um you can style that a certain way and
then it doesn't matter if it's an h2 and
h3 and h4 and h5 and h6 not an h
whatsoever it could just be text and it
would always look the exact same way
because you're styling a class and not
an html element the styling does not
rely on a specific html structure in
this
method right here
it absolutely relies on a specific html
structure and if you change to have two
images or you change this to an h4
you lose your styling and then you're
forced to go make a change in a second
place you're doubling the amount of work
that you have to do
okay so that was the example there
so i think you've seen now the problems
with the old method let's talk about the
new method so what i'm going to do here
is just quickly we'll use a text and i'm
going to use text l to make this big
actually let's do text xl just so you
guys can see very easily and we're going
to talk about the structure of bim so
bim like this b-e-m stands for block
that's the b
element that's the e
and m that's the modifier okay and so
let's talk about what makes a block what
is a block a block is a reusable
component it's something that stands
alone and can be used anywhere on the
website so if we look at something like
these team cards a team card one of them
not all of them together just one card
is a component i can use that card here
i can use that card on a different page
it will make sense right because it's
somebody's bio card it's a standalone
component that in bim is a block
everything that goes inside of a block
is an element for the most part now
we'll come back to that in just a second
but this image right here is an element
of this block this heading isn't well i
can't highlight this element is a
element of this block this heading this
little tagline here their title is an
element of this block you get it right
and then the bio is an element each icon
is an element and then you also have
invisible elements right where this
image might have a wrapper and so that
wrapper is an element of the block this
text and icons may have a body wrapper
or like an inner wrapper that is an
element of the block as well so you can
have visible elements you can have
invisible elements now can you use let's
say you had something where you needed
to put a button inside here a button is
a block because a button obviously is
used anywhere on the website right so a
button is a block can you have a block
inside of a block yes you can have a
block inside of a block
how you handle that is a little bit
different but
for the most part you're thinking about
a block is a component elements go
inside the block and then that leaves us
with a modifier a modifier is when you
take either a component like this a
block and you change how it looks not
its structure necessarily just how it
looks so let's say you wanted a dark
version of one of these cards you would
use a modifier to make it dark and bim
makes modification very very easily i'll
show you exactly how that's done we're
going to build these cards we're going
to show you how to do every step of the
process okay
so you can also modify elements so an
element inside of a block can also have
its own modifier and sometimes you make
the decision of do i want to modify the
element or do i want to modify the block
which can modify the elements modifying
the block which is the parent item can
absolutely modify its children and a lot
of times that's the most efficient way
to do it but when we get there we'll
talk about that more okay so we know
what a block is we know what elements
are and we know what modifications are
now what we have to talk about is the
actual structure of class naming
so if i was going to do this block right
here let me pull this over
all right let me check on my recording
make sure we're all still good yeah we
are okay
so if i was going to create this block
right here i need a name for my block
that is semantically accurate and so
what i'm going to call this is a team
card right so this is a team member now
you could put team member card or you
could put team card i'm going team card
because i like shorter names all right
but as long as it's still semantically
accurate people can understand what it
is then you're good to go there's no bim
police that are going to come out of the
woodwork and arrest you because you
didn't put team member card instead of
team card right um you just make sure
it's semantically accurate and and
people can grasp what it is so the way
you start out is with the block right so
there's a team card
and then i'm just going to duplicate
this
i want to space these out a little bit
so i'm going to do an owl s okay
so you have team card that goes on your
block
then elements every element every single
element that you put inside of a block
needs a custom class because we don't
want to have to style html elements
right we just talked about why that's a
problem we're going to target classes
that are part of this card component so
every element needs its own class and
the way that you attach
in the actual uh css class name
structure the way that you attach
elements to cards or elements to blocks
i'm sorry there's a lot of terms
elements to blocks is with double
underscore okay so i would put team card
double underscore and then i would put
the name of the element so this is going
to be the image or you could say
headshot right it may be better to use
headshot because that's more
semantically accurate right it it leaves
nothing to the imagination of like what
could the image be right maybe these
were images i don't know those are icons
but
somebody may misinterpret if you say
headshot nobody's gonna misinterpret
that right so we're gonna say team card
headshot as an example
so now you see that the headshot when
you look at the class you know okay
there's a team card block which is it i
know that this is a reusable component
basically um and then
there's a headshot inside of that team
card i can know that just by looking at
the names there's no guessing whatsoever
now i'm going to
duplicate this again and we're going to
come over here and we're not going to go
over there i keep going to the right i
need to go to the left alright so now we
have let's say there's a heading right
or the person's name
all right so we can do team card name so
name is more semantically accurate than
heading now you know i i do heading a
lot right um i'm gonna change this to
name so we know that there's a team card
we know there's a headshot in the team
card we know there's a person's name in
the team card okay so now i'm gonna
duplicate again we're gonna take a look
at the next thing so this could be job
title right so team card
you could do
job title or you could do
title all right
it doesn't matter either way as long as
you're you know you're giving it its own
class and it's semantically accurate
okay if we did job title very important
here one dash always put dashes as
spaces so anything that would be a space
becomes a dash you don't want to do this
you don't want to do like job title like
that because when you have longer names
it makes this very unreadable it's very
it takes a lot of focus and
concentration to figure out what the
heck this is
versus this is much easier to read and
this is the standard like in urls it's
the standard this is just the standard
okay
now when we get to modifiers you're
going to see why a double dash is
important versus a single dash all right
but we're going to keep going with one
more thing right
remember i said there's an invisible
element maybe this image wrapper so
there's a div wrapping this image that's
the image wrapper all right so what we
want to do is we're going to come down
here and instead of headshot i'm going
to do headshot dash wrapper
so i have a team card which has a
headshot wrapper and it has a headshot
and just by looking at the names i know
that that headshot is inside the
headshot wrapper that's what a wrapper
is for right
then i know it has a name i know it has
a job title and then it also has let's
just say an icon right
so we're going to do
and i can do here i could do social icon
so i just want you to look at the
organization here and we're going to
talk about one more thing of not to do
with bim and i'm going to call myself
out because i've done this in the past
and i'm saying flat out just don't do
this do it do it the way i'm i'm
explaining it here in in bim 101 okay
so
i want you to see the
organization that's going on here i want
you to see the semantic accuracy that's
going on here that anybody could come
here and and look at this and know
basically what the structure of the
component is all every element that's
involved in here i didn't list them all
but it's it's enough for you to get the
picture right
let's add one more thing
there's going to be a team card
double dash we're going to modify the
team card and modifiers use a double
dash and we're going to modify it with
dark so i know there's a team card and i
know there's a team card dark version
all right
now the question is do i need to create
a bunch of classes for the dark version
and the answer is
no you don't because you're modifying
the parent and we can modify the
children using the parent modifier class
without creating a bunch of extra class
names in bim this is called a mix and
this is very very powerful and it makes
modification very easy and you're going
to see exactly how it works when we
actually build this component okay
but i mean look at the organization now
ask yourself does this pass the
three-month rule does this pass the
six-month rule absolutely because six
months from now you're going to come
back and you're going to know exactly
what a team card is you're going to know
what all these components are and here's
the biggest thing there's no class
collision there's no chance of class
collision you know that
it's not like there's a random social
icon class or there's a random name
class like we saw in some of our bad
examples
or a random headshot class these are
physically linked to team card in the
class name these have not been used
anywhere else for any other component i
can guarantee that 100 which means that
my website is safe to edit and build
upon
safe to iterate on safe to make changes
to because i know there's no there's no
chance of class collisions so there's no
bloated code there's no having to rework
things there's no having to do
workarounds
i know that this component is
is super clean squeaky clean all right
squeaky clean um all the development is
like this on the build so i know all of
the development is squeaky clean this is
what you want to try to achieve now
let's see how we actually build
something with this okay so i'm going to
go ahead and we're going to delete these
let me go into the structure panel here
and i'm going to dismiss this meeting
notice okay so we're going to go delete
delete delete delete delete delete okay
now we're back to a clean slate
all right so oh i was going to say one
more thing sorry let me add a text back
and this is very important though so pay
attention all right so you don't want to
do this
team card and then target something like
team card headshot this is not necessary
in bim and in fact this is discouraged
in bim this is not flat css this is
adding specificity and it can lead to
specificity issues as well so you want
to and remember we talked about the
efficiency of browsers having to read
left to right and follow the string you
don't want to do this
with the caveat of when you're modifying
you'll you'll be doing this but in
general you want to avoid this as much
as possible so literally when you're
writing css let me go into style sheets
i'm going to create a style sheet called
bim we're going to need this in a minute
anyway i'm going to zoom in and if i was
writing css to style my team card it
would be team card and then styling goes
here and then it would be
team card
double underscore and we'll do headshot
as an example okay styling goes here and
then it would be t and i'm doing this
because you're not actually going to see
this happen because we're using oxygen
so a lot of this stuff is going to be
done inside of oxygen but i want to show
you what the css actually ends up
looking like right
so team card double underscore uh title
or it would be what was it was a
person's name okay so and i'll just do
let me just copy this and make it real
fast right so this is the person's name
and then we have another one which was
the person's title
team card okay
uh title goes here all right perfect and
then you have your icons or your icon i
have a social icon i think is what we
called it social icon okay see how flat
this is
it's literally the browser can go
straight from top to bottom right it
doesn't have to go left to right at all
um this is
bim this is ultra clean this is ultra
efficient this is what you're trying to
achieve okay all right just wanted to
show you that real quick
okay let's go ahead and actually get to
building so i'm going to zoom out here's
our example right here i'm going to try
to use vanilla oxygen so i'm going to
avoid using
automatic css for anything we'll just
use straight up vanilla oxygen that way
everybody can easily follow along all
right the first thing i want to do is
just quickly whip up this uh this grid
which is going to be harder because i'm
not using automatic css but we're going
to add a div
and this can actually have its own class
right so you could say um this is going
to be a grid for team cards so you can
say team cards grid right so we'll do
team cards uh grid just like this single
single dashes team cards grid
all right now i'm going to enable the
grid we're gonna go with a hundred
percent on the width here
and then we're going to say the column
count is gonna be three the minimum
width is going to be two the gap is
going to be
uh in
we'll just stick to rims we'll make that
super easy so we'll do three rims as our
gap our gap here is gonna be three rims
as well we do wanna stretch our
cards horizontally and vertically
and i think that should be good enough
all right we're going to create a div
now
okay and this is going to be our first
component our card right this is the
thing that's reusable everywhere on the
website so i'm going to say team card
that's what we're going to call it right
we already discussed what our naming
convention is going to be so this is
going to be a team card and the first
thing i'm going to do is just add all of
my html elements in there so i'm going
to add my wrappers my images my headings
my text all the stuff that i actually
need before i get into styling the card
so i'm going to take a look at this and
this this will help you from a
standpoint of structure as well just
being able to look at components and say
what is needed to build this thing well
we already added the div for the actual
card itself so what else do we need we
need a wrapper for this image it's
always smart to put a wrapper on an
image that's a div and then the image is
inside the div
and the reason is it gives you more
flexibility in the future
you can do different padding spacing
flexibility with that you can do uh one
one of the big ones is pseudo elements
because you can't attach pseudo elements
to images
so if you have a wrapper for the image
you now have pseudo elements available
to you so it's just smart good practice
to have a wrapper for your images so we
have a wrapper and then an image we're
gonna have a heading we're gonna have
text and then we're gonna have more text
so two texts then we're gonna have a
wrapper for our icons and then we're
going to have the actual icons and then
those icons need to be link wrappers so
that they can be
linkable clickable okay
all right so let's go ahead and just
start dumping elements in here so
there's going to be a div
that's our image wrapper there's going
to be an image inside of that div
perfect now i'm going to grab my whole
thing let me let me open the structure
panel as well so you guys can see the
structure here
all right so you're looking at
this right here um no this right here so
i'm going to rename this this is going
to be our team
card this doesn't have anything to do
with classes or styling or anything else
this is just structural organization in
the builder
this i'm not going to give everything a
name just watch the team card you can
see the structure get built underneath
it all right so i have the team card
selected i'm now going to add my heading
this is going to be an h3 i want to
change that now so i don't actually
accidentally forget so that's going to
be an h3
then i'm going to use text below that
i'm going to have more text below that
oh i forgot one thing um so we need a
wrapper for our body text so all this
section that's another invisible
component
would probably be best served to have a
wrapper it's not required but
it would it's going to give you more
options in the future okay and i'll
explain what one of those options might
be so i have my team card selected i'm
going to add a div
and this div is going to be the wrapper
for all of this text-based content right
here so i'm going to move this up i'm
going to drag my heading into that div
i'm going to drag my text in i'm going
to drag this other text in i'm going to
make sure the heading's at the top
then i'm going to also in this wrapper
and let's see should we do it inside the
wrapper or outside i would say inside
the wrapper we also have another div
and this div is going to be the wrapper
for our icons
and then i need a icon in here just one
because i want to do something to it
before i duplicate it okay
all right so all of our html elements
are now piled into this team card the
structure is the way that it needs to be
i before i do anything else absolutely
before i do anything else etch this into
your mind
you have to give every element a class
we talked about this a little bit ago
but every element now needs a class so
what i'm going to do is grab the image
and this is going to be team card double
underscore
head shot remember this is my head shot
image okay
good then i'm going to click on this
little up and that's going to grab the
wrapper and so i'm going to say team
card and i can look over here to make
sure that it's grabbing the wrapper team
card headshot wrapper
bam so now those two first elements have
custom classes and they're following bim
right we'll look at the
um selectors panel in just a minute and
you'll see the organization
now i'm going to grab this heading this
is gonna be team card double underscore
and this actually we're not gonna call
heading we talked about calling this um
name like the person's name so team card
name
and then
the next one down is this little title
right here um so we're going to call
this team card double underscore title
all right and then we're going to
do this one which is the their bio so
we'll do team card bio
team card bio perfect
now we're going to grab the oh we didn't
grab the wrapper yet okay so this
wrapper right here
needs team card and you can call these
um content wrappers
a lot of different things i typically
use inner so there's an inner wrapper or
you could do um
body wrapper or something like that
let's do let's do body wrapper all right
um next is this wrapper for the icon so
we're gonna do team card double
underscore icons
wrapper
and i do it plural because i'm letting
you know it wraps all the icons if i did
icon wrapper it might seem like it only
wraps one icon but if it's the icons
wrapper then we know just by reading it
that it wraps all of the icons okay
so i'm going to add that icons wrapper
and then i'm going to
grab the icon itself and this is going
to be a team
card double underscore icon
perfect notice i'm not nesting anything
it wasn't team card
icons rapper double underscore icon it's
not that i know i've i've done that once
or twice in the past before in other
tutorials it's not that just don't do
that okay
i'm going back on that it's official
don't do that all right so team card
icon is the class that i want and now
that i've given it a class i'm free to
duplicate it all right so we have three
uh icons now
now that everything has its own custom
class i'm free to start styling things
okay
so let's go ahead and whip up the
styling of this card i'm gonna start at
the top we're gonna grab the team card
make sure you're on the class every time
you style something make sure you're on
the custom class all right so we're
going to add padding to start out with
i'm going to use m units i'm going to
make
i'll do 1m
because it's actually it's not a lot of
padding it's just a little bit of
padding so i'll do 1m we're going to add
a border real quick so we're going to
add a ddd colored border just like a
light gray and of course you know
the borders area in oxygen always
completely lags out on me
and i don't think it's just me
in fact i want you guys to check and let
me know if it's just me look at that
look how long that took i typed that
like eight seconds ago i'm gonna click
solid and watch it's gonna take like
five six seconds for it to show up
okay so i've got that let's do a border
radius while we're here so we don't have
to come back to this god awful borders
panel i'm going to do 0.25 m because
it's just a little tiny uh border
we need to make sure this is one pixel
so it's a small border
all right that's good to go what else do
we need to do we need a box shadow so
we're going to go effects box shadow i'm
just going to select black and we're
going to come down to like
i don't know 10
and then we're going to do a 1 pixel
horizontal offset maybe a 6 pixel
vertical offset
20 blur and 0 on our spread
okay so now we have our shadow we have
our border
our padding that looks good next thing i
want to do is and this is why i have a
wrapper team card body wrapper see how
this padding right here is kind of small
but it looks like there's actually more
padding in this bottom part and that's
what that wrapper gives us the ability
to make this easy so i don't have to
manipulate individual elements in here
or hope that you know like
these would be fine the the heading the
tech because they're not long enough but
if you had a really long name it may
stretch to all the way over here and
that wouldn't look very good right so
this absolutely needs its own kind of
padding in here so i'm going to use
we'll just stick with m's for now so i'm
going to do padding m's and we'll put 2m
and then apply all just like that and so
that takes care of my
extra padding in the lower part of this
card but i do also on my team card body
wrapper want to go vertical and center
with our flex alignment all right
wow let's all right come on oxygen
vertical and then center
perfect so now you can see the icons
automatically centered themselves
what i also want to do is typography
text alignment center is going to make
sure all my text is center aligned which
if you look at this card it's pretty
much all center aligned no issues there
okay let's put somebody's actual name in
here so we're going to do luke
jacobs
now i want to make the point here he's a
marketing manager
that you would not be doing this
manually
to really follow best practices here we
would be using a custom post type and a
repeater to query these items onto the
page but this is that's beyond the scope
of this tutorial right we're just
talking about bim and styling and
organization okay so i'm going to go to
lorem ipsum real quick and i'm just
going to grab this guy's bio
this guy's bio right
we're going to put it in right here so
luke jacobs is a marketing manager and
then what i'm going to do is grab the
wrapper that's on these icons
and now we can go horizontal flex with
these
and we can also add a gap here and i'll
just do a gap of 1m maybe or maybe 0.5 m
okay perfect
and i can uh let's let's style some more
spacing so let's tackle this team card
bio if we look at this we have a little
bit less line height a smaller text for
sure and then we need some
margin on top and bottom okay
so i'm going to change the font size
first we're going to go with 1.6 i'm
going to change the line height to 1.4
somewhere in there i can change my color
let's just do
um nine nine nine no let's do five five
five
seven seven seven let's do seven seven
seven
and then let's do
top and bottom margin so m of let's try
one first bottom m of one
all right let's take a look here
it's looking like maybe 1.5 and 1.5
would do the trick okay so now we have
and normally i would be using automatic
css i wouldn't be guessing at numbers i
would just be using variables um
it would be it would be much easier but
nevertheless we're using vanilla oxygen
so now what i want to do is change these
into their icon so we have facebook
twitter and linkedin so this is going to
be facebook i'm going to select this one
this one's going to be twitter
twitter
choose that one this one's going to be
linkedin
and that one's going to be that and then
they also need to be and look i'm on the
class so if i change this to solid
they're all going to change to solid
right and then they can all have a
background color we'll do
uh
e5 e5 e5 maybe
yeah okay that's fine we'll do that
i also need to change the icon size
maybe something like 18 space around
icon maybe something like 12
10
16.
let's check these
though that's really close okay um
good so no problem there
how's our general spacing looking that's
looking pretty good i mean we're using a
different font and all that stuff this
marketing manager thing needs to
definitely be
uh 777 probably as well font size rem of
1.5 1.4 let's do 1.4
okay
all right that's looking pretty good
let's do
i think that's all right let's add the
actual photo in so i'm going to save
this
save
okay and save
perfect
all right let's browse
and let's throw
all of these downloads
in
okay upload upload upload all right so
here's this guy
so we're gonna grab him
insert
there we go and then i'm going to go
width of 100
i'm gonna make sure that the size is
full so it's large enough to actually go
all the way across there we go
and object fit i'm going to change to
cover
and
if all the images weren't the same
height i believe they are but
just if they weren't it's you want to
set a height on these
and so we'll do a ram of uh 50 no that's
too big 40 30 35
all right we'll do 35 rim and because i
did object fit cover it's never going to
warp the image right a lot of people are
afraid to put heights on images with
widths because it can it can warp the
image but when you use object fit cover
you're not going to run into that
problem and oxygen 4.0 actually puts
that right there for you so it's very
easy or an automatic css you can just
drop an object fit cover class onto the
thing
or you can just write object fit cover
in the custom css there's a lot of ways
to accomplish it but this makes it
super easy to attach to a custom class
okay i also on this headshot
i want to change the border radius so
we're going to make the border radius
0.25 m to exactly match the radius of
our card i'm going to go ahead and save
our work here because that's always a
good idea inside of oxygen
and let's take a look at this on the
front end so we're going to go exit the
front end
perfect so there's our team card
component right here now remember guys
don't leave because we still have to
make a dark version of this and i want
you to see how modification works in bim
so we've you know we've got a pretty
good looking card here right all right
so i can duplicate this card now with
confidence because i've created a nice
globally styled component i can change
this image if i
what happened okay i can change this
image if i want to so this is going to
be her
and this other one is going to be other
dude buddy over here
wow what i don't know what oxygen's
doing with it's like blacking out on me
um and then it comes back i don't know
if that's my screen recording or if
that's oxygen okay
so they're not all luke jacobs we're
gonna sarah grant philip hunt
sarah grant and then this is a phil lip
hunt cool and they can all be marketing
managers whatever so there's our three
cards now let's take a look at some
things before we move on like
we have a beautiful card the question is
is the underlying framework the
underlying styling as beautiful as clean
as the visual aspects of this card well
let's go to selectors right so we go to
our selectors panel gonna open up our
selectors and i don't think you guys can
see so i'm gonna move this up here above
my head and i'll scroll down
okay we're back i accidentally closed
the the screen recording software okay
um anyway so let's let's take a look at
this so we have
uh look at this team card team card head
shot team card head shot rapper team
card name team card title team card bio
team card body wrapper team card icons
rapper team card icon all organized they
all clearly go together you can not even
know what this thing looks like and look
at the class names and the structure and
know that okay we've got a block called
team card here's all of our elements
nothing is currently being modified
it's just easy it's so simple and it's
so clean and it's so scalable watch how
scalable this is right so if somebody
comes along they're like hey the um
the name
part of that card needs to actually be
the um a different color let's say they
need to be red okay so i go to team card
name change the text color to red they
all turn red it doesn't matter if
there's three of them 30 of them 300 of
them or 3 000 of them they all turn red
and i can change that with confidence
knowing that this class has not been
used on any other component on this
website
so very very scalable very very
maintainable any part of this card i can
style differently i can change the
styling and i can do it with confidence
and i can know that all of my components
are going to look and feel exactly the
same way okay so what we have to do now
is create a
modified version of this card we want to
create a dark card and in order to do
that i need to select the card and i
need to create a modifier class we're
going to modify the team card so we're
going to write team card and then
modifier in bim is a double dash and i'm
going to write dark and now
unfortunately we have to go in it's
better to go into a style sheet and do
this because we have to target some
things specifically and i also want to
we don't want to bounce back and forth
between build or style sheet build or
style sheet right because some of these
things just cannot be targeted properly
inside of oxygen so i'm going to go
ahead and open up style sheets and i'm
going to open my bim style sheet one
little note here is
i don't make a style sheet called bim
right make a style sheet called whatever
you're styling so i would make a style
sheet called team cards and that would
put all my team card styling into the
team cards style sheet so that keeps
your style sheets nice and organized all
right i'm going to zoom in here
and i know that this card in the middle
has the team card dark class and that's
what i'm going to be targeting team card
double dash dark and this is really the
only time in bim where you actually use
specificity right so under my team card
dark i want to actually just my team
card dark in general i want to change
the background color of so we're going
to do background color and we're going
to do one one one on our team card dark
notice i didn't do this i didn't do team
card team car dark right
it's i keep it as flat as possible so
i'm just targeting team car dark gets
this background color and you see the
effect that we get there now we need to
target the elements inside of here right
so i'm gonna do team card double dash
dark and then i'm going to target the
team card title right or the team card
name the person's name
so i can do this and i'm going to do
color and we'll make the team card name
fff so it'll be pure white
and then i want to target team card dark
so remember i'm only changing this thing
if the modifier is present right so team
i'll zoom in a little more for you team
card dark we're going to target the team
card
double underscore title
and this is going to be color of let's
do
so the background is one one one let's
try four four four
no
eight 888
999 let's make it a little lighter just
like that 999 okay
now if i also want the body text to be
that color i can copy this
make a comma and paste and then i
changed this to
bio right because that was the bio text
so now the bio and the title are the
same exact color and this is a more
efficient way to write the css all right
i know these icons for sure um we we
want those to be a different color right
so i'm gonna do team card double dash
dark and then team card double
underscore icon
and i need to see how these are
structured i wonder if they use
background color
let's just try red oh they do check that
out okay awesome i'm just gonna leave
that for a minute and then border color
uh red as well awesome that's good
and then the icon color itself can it be
white yes okay this is gonna be easy to
target and look i didn't need to do like
this like target an svg remember we
talked about
try to avoid styling html elements with
your css style things with custom
classes notice i also did not have to do
team card double underscore uh icons
wrapper
and then team card icon you'll see a lot
of people do this and this is what i was
talking about with specificity and left
to right processing and non-flat css we
want the css to be as flat as possible
so i only am targeting team card dark
team card icon i'm making my changes
there okay
so let's see what we actually want to do
with our background color we may want to
go with something like four four four
yes i believe that's what we want to do
border color is going to be the same
four four oh not fff four four four
and then our color is going to be
something like
777 now that's that's not enough 999.
we'll do 999 on that okay
and that's it so a little bit of css and
look how organized this css is and
anybody can come and see exactly what's
going on here they know exactly what's
changing what we're targeting there's no
questions
there's no uh class collision potential
super scalable
super uh manageable
everything is good to go so now watch
this i'm going to take off the let me
zoom out we don't need to be all zoomed
in anymore
so i'm going to grab my card here i'm
going to remove the team card dark let's
say we wanted philip philip we want you
to have the dark card okay so we're
gonna say team card
dark
bam and now philips card is dark and
everything has changed to match it i
didn't do the hovers on the icons and
all that stuff but you get the point
right what if we wanted luke to also
have a dark card maybe we want sarah to
stand out by having um
i'll do team card dark
by having the only light card so i'll do
team card dark here so now luke and
philip have dark cards and she has a
light card see how this is a modifier
class and we didn't have to create all
new classes for all these things to
create a dark card we created one
modifier class and we leveraged that
class to target the elements that are
part of this block this component this
is bim
and this is absolutely a game changer
for building your websites for all of
the reasons that we just covered let me
go back to here
back to camera okay so i hope this first
of all i hope it made sense i know we
covered a lot of stuff um if you found
this helpful
hit like hit subscribe drop a comment
below let me know some things like hey
have you been using bim already how has
it changed your development i want you
to let me know in the comments
did you not even know what bim was
before you watched this video drop a
comment below and let me know if this
video made sense to you if you have any
questions if you have any questions drop
those as well as you guys know i go
through and respond to every single
comment i'm going to try to help you as
much as as possible and i will be using
bim i've already been i already used bim
and all my other tutorials here's the
official tutorial on bem you'll see me
using it more
in future tutorials so you're going to
pick up more and more as we go along of
course if you want more in-depth stuff
super granular
on not just development but agency
related business stuff freelancer stuff
seo
uh accessibility
join the inner circle the inner circle
is where all that really gold stuff is
at if you think these free tutorials are
gold
the inner circle is where the real gold
is okay
but that's it that's the end of this
tutorial thank you guys uh if you see
anybody asking about them or have any
questions about bim share this video
with them love you guys i'll be back
very very soon i'm out peace
