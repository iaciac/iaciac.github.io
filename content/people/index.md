---
title: People
date: 2022-10-24

type: landing

sections:
  - block: people
    content:
      title: The team
      # Choose which groups/teams of users to display.
      #   Edit `user_groups` in each user's profile to add them to one or more of these groups.
      user_groups:
          - Principal Investigator
          - Current members
          - Grad Students
          - Administration
          - Visitors
          - Alumni
      sort_by: Params.last_name
      sort_ascending: true
    design:
      show_interests: false
      show_role: true
      show_social: true

  - block: markdown
    content:
      title:
      text: |
        <p style="text-align:center">Interested in joining or visiting the group? See <a href="/contact/#work-with-us">how to get in touch</a>.</p>
    design:
      columns: '1'
      spacing:
        padding: ['0', '0', '30px', '0']

  - block: markdown
    content:
      title:
      subtitle: ''
      text:
    design:
      columns: '1'
      background:
        image: 
          filename: palma-flock.jpg
          filters:
            brightness: 1
          parallax: true
          position: center
          size: cover
          text_color_light: true
      spacing:
        padding: ['20px', '0', '20px', '0']
      css_class: fullscreen


---