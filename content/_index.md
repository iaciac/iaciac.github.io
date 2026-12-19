---
# Leave the homepage title empty to use the site title
title: 
date: 2024-01-10
type: landing

#<!--Custom spacing-->
#<div class="mb-4"></div>
#cta:
 #label: About
 #url: about

sections:
  - block: hero
    content:
      title: #|
        #-1 Lab
      image:
        filename: welcome.png
      text: |
        <br>
        
        Welcome! We use physics, mathematics, data and network science to understand how **social and ecological systems** behave, from groups and contagion to discovery processes.

        Our approach is deeply interdisciplinary: we apply network science to questions ranging from gastronomy and culture to animal behaviour and ecology.

        We are part of the [Network Science Institute](https://www.networkscienceinstitute.org/) at [Northeastern University London](https://www.nulondon.ac.uk/).
    design:
      background:
        gradient_end: '#ffffff'
        gradient_start: '#fffae0'
        #'#d9efff'
        text_color_light: false
  
  - block: markdown
    id: themes
    content:
      title: Research themes
      text: |
        <div class="theme-grid">
          <a class="theme-card g1" href="/research/#social-networks-and-group-interactions">
            <div class="theme-band"><i class="fas fa-users"></i></div>
            <div class="theme-body">
              <h3>Social networks and group interactions</h3>
              <p>How do social ties and groups form, evolve and shape what individuals do?</p>
              <span class="theme-more">Explore&nbsp;›</span>
            </div>
          </a>
          <a class="theme-card g2" href="/research/#contagion-and-tipping-points">
            <div class="theme-band"><i class="fas fa-virus"></i></div>
            <div class="theme-body">
              <h3>Contagion and tipping points</h3>
              <p>How do behaviours, norms and diseases spread, and why do some catch on suddenly?</p>
              <span class="theme-more">Explore&nbsp;›</span>
            </div>
          </a>
          <a class="theme-card g3" href="/research/#discovery-and-innovation">
            <div class="theme-band"><i class="fas fa-lightbulb"></i></div>
            <div class="theme-body">
              <h3>Discovery and innovation</h3>
              <p>How do people and societies discover the new, and how does each novelty open the door to the next?</p>
              <span class="theme-more">Explore&nbsp;›</span>
            </div>
          </a>
          <a class="theme-card g4" href="/research/#network-gastronomy">
            <div class="theme-band"><i class="fas fa-utensils"></i></div>
            <div class="theme-body">
              <h3>Network gastronomy</h3>
              <p>How do we cook, from the ingredients we combine to the culinary traditions of world cuisines?</p>
              <span class="theme-more">Explore&nbsp;›</span>
            </div>
          </a>
          <a class="theme-card g5" href="/research/#ecological-networks">
            <div class="theme-band"><i class="fas fa-leaf"></i></div>
            <div class="theme-body">
              <h3>Ecological networks</h3>
              <p>How do species depend on one another, and how can we uncover hidden interactions from incomplete field observations?</p>
              <span class="theme-more">Explore&nbsp;›</span>
            </div>
          </a>
          <a class="theme-card g6" href="/research/#animal-behaviour">
            <div class="theme-band"><i class="fas fa-crow"></i></div>
            <div class="theme-body">
              <h3>Animal behaviour</h3>
              <p>How do animals communicate, coordinate and decide together, and what can their interaction networks reveal?</p>
              <span class="theme-more">Explore&nbsp;›</span>
            </div>
          </a>
        </div>
        <p class="theme-all"><a href="/research/">All research themes&nbsp;›</a></p>
    design:
      columns: '1'
      background:
        gradient_end: '#ffffff'
        gradient_start: '#d9efff'
        text_color_light: false
      spacing:
        padding: ['40px', '0', '40px', '0']

  - block: markdown
    id: pi
    content:
      title:
      text: |
        <div class="pi-strip">
          <img src="/author/iacopo-iacopini/avatar.jpg" alt="Iacopo Iacopini" class="pi-photo">
          <div class="pi-text">
            <div class="pi-name">Iacopo Iacopini</div>
            <div class="pi-role">Associate Professor of Network Science · Network Science Institute, Northeastern University London</div>
            <p class="pi-bio">I am a network scientist working on collective behaviour, innovation and the structure of interactions, from pairs to groups, in social, animal and ecological systems. <a href="/about/" class="pi-more">More about me&nbsp;›</a></p>
            <div class="pi-links">
              <a href="https://scholar.google.co.uk/citations?user=2I-lM40AAAAJ"><i class="fas fa-graduation-cap"></i> Scholar</a>
              <a href="https://orcid.org/0000-0001-8794-6410"><i class="fab fa-orcid"></i> ORCID</a>
              <a href="https://github.com/iaciac"><i class="fab fa-github"></i> GitHub</a>
              <a href="https://www.linkedin.com/in/iacopiniiacopo"><i class="fab fa-linkedin"></i> LinkedIn</a>
              <a href="https://bsky.app/profile/iaciac.bsky.social"><i class="fas fa-cloud"></i> Bluesky</a>
            </div>
          </div>
        </div>
    design:
      columns: '1'
      spacing:
        padding: ['30px', '0', '30px', '0']

  - block: markdown
    id: community
    content:
      title: Community
      text: |
        <div class="logo-strip"><a class="logo-tile t-cng" href="/community/#complexity-next-gen" title="Complexity Next Gen"><img src="/community/cng-logo-white.png" alt="Complexity Next Gen"></a><a class="logo-tile " href="/community/#complexity-72h" title="Complexity 72h"><img src="/community/complexity72h.jpg" alt="Complexity 72h"></a><a class="logo-tile " href="/community/#complexity-meets-heritage" title="Complexity Meets Heritage"><img src="/community/complexity-meets-heritage.png" alt="Complexity Meets Heritage"></a><a class="logo-tile t-crab" href="/community/#crab" title="CRAB"><img src="/community/crab.jpg" alt="CRAB"></a><a class="logo-tile t-topo" href="/community/#toponets" title="TopoNets"><img src="/community/toponets.jpg" alt="TopoNets"><span>TopoNets</span></a><a class="logo-tile " href="/community/#xgi" title="XGI"><img src="/community/xgi-logo.png" alt="XGI"></a></div>
        <p class="theme-all"><a href="/community/">All community initiatives&nbsp;›</a></p>
    design:
      columns: '1'
      background:
        gradient_start: '#d9efff'
        gradient_end: '#fffae0'
        text_color_light: false
      spacing:
        padding: ['50px', '0', '40px', '0']

  - block: collection
    content:
      title: Latest News
      subtitle:
      text:
      count: 5
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: news
    design:
      view: compact
      columns: '2'
      background:
        gradient_end: '#ffffff'
        gradient_start: '#d9efff'
        text_color_light: false
  
  - block: markdown
    content:
      title:
      subtitle: ''
      text:
    design:
      columns: '1'
      background:
        image: 
          filename: london-tunnel.jpg
          filters:
            brightness: 1
          parallax: true
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['20px', '0', '20px', '0']
      css_class: fullscreen

  - block: collection
    content:
      title: Latest Blog Posts
      subtitle:
      text:
      count: 3
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: posts
    design:
      view: showcase
      columns: '2'      
      flip_alt_rows: true
      background:
        gradient_start: '#d9efff'
        gradient_end: '#fffae0'
        text_color_light: false

  - block: markdown
    content:
      title:
      subtitle: ''
      text:
    design:
      columns: '1'
      background:
        image: 
          filename: vdf-fog.jpg
          filters:
            brightness: 1
          parallax: true
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['20px', '0', '20px', '0']
      css_class: fullscreen

  - block: collection
    content:
      title: Featured Publications
      count: 6
      filters:
        folders:
          - publication
        featured_only: true
    design:
      view: citation
      columns: '2'
      background:
        gradient_end: '#d9efff'
        gradient_start: '#fffae0'
        text_color_light: false

  - block: collection
    content:
      title: Latest Publications
      text: ""
      count: 8
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      view: compact
      columns: '2'
      background:
        gradient_start: '#fffae0'
        gradient_end: '#ffffff'
        text_color_light: false

  - block: markdown
    content:
      title:
      subtitle: ''
      text:
    design:
      columns: '1'
      background:
        image: 
          filename: fermo-campagna.jpg
          filters:
            brightness: 1
          parallax: true
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['20px', '0', '20px', '0']
      css_class: fullscreen

  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./publication/" cta_text="See more publications →" %}}
    design:
      columns: '1'
      background:
        gradient_start: '#fffae0'
        gradient_end: '#ffffff'
        text_color_light: true
---
