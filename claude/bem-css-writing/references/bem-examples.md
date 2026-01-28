# BEM Examples

## Team Card (Block + Elements + Modifier)

HTML:

    <article class="team-card team-card--dark">
      <div class="team-card__headshot-wrapper">
        <img class="team-card__headshot" src="/img/alex.jpg" alt="Alex" />
      </div>
      <h3 class="team-card__name">Alex Rivera</h3>
      <p class="team-card__title">Lead Designer</p>
      <p class="team-card__bio">Short bio goes here.</p>
      <div class="team-card__icons-wrapper">
        <a class="team-card__icon" href="#">LinkedIn</a>
      </div>
    </article>

CSS:

    .team-card { /* base styles */ }
    .team-card__headshot-wrapper { /* wrapper styles */ }
    .team-card__headshot { /* image styles */ }
    .team-card__name { /* name styles */ }
    .team-card__title { /* title styles */ }
    .team-card__bio { /* bio styles */ }
    .team-card__icons-wrapper { /* icons wrapper styles */ }
    .team-card__icon { /* icon styles */ }

    .team-card--dark { background: #111; }
    .team-card--dark .team-card__name { color: #fff; }
    .team-card--dark .team-card__title,
    .team-card--dark .team-card__bio { color: #999; }

## Block Inside Block (Button inside Card)

HTML:

    <article class="team-card">
      <button class="button button--primary">Contact</button>
    </article>

CSS:

    .button { /* button base styles */ }
    .button--primary { /* primary variant */ }

## Element Modifier vs Block Modifier

Element variant (intrinsic to the element):

    .person__eye--blue { /* blue eye only */ }

Block state affecting an element (state driven by block):

    .person--handsome .person__face { /* face changes when person is handsome */ }

## Scope Boundaries (Avoid Over-scoping)

Prefer separate blocks:

    .room { }
    .room__door { }

    .person { }
    .person__head { }

If a person is inside a room, bridge them in markup or with a low-specificity selector:

    .room .person { }
