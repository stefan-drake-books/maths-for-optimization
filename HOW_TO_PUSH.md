# Publishing this folder as the companion repository

The pen-name edition prints this address on the copyright page and in the
preface:

    github.com/stefan-drake-books/maths-for-optimization

It must exist and be public before the new edition goes on sale.

1. On GitHub, signed in to your own account, create a free organisation named
   `stefan-drake-books` (+ menu, New organization). Leave its public email, website and
   location blank, and check under People that your membership reads Private.
   If the name is taken, pick another and tell Claude, because the address is
   printed in the book and the interiors must be rebuilt.
2. In the organisation, create a new public repository named
   `maths-for-optimization`. Do not add a README or a licence there; this
   folder already has both.
3. In a terminal, from inside this folder:

       git init -b main
       git config user.name "Stefan Drake"
       git config user.email "stefan-drake-books@users.noreply.github.com"
       git add .
       git commit -m "Companion code for Maths for Optimization"
       git remote add origin https://github.com/stefan-drake-books/maths-for-optimization.git
       git push -u origin main

   The two `git config` lines matter. Without them the commit records your
   own name and email, and anyone can read those.
4. Open the address above in a private browser window, signed out. Check that
   it loads, that the commit author reads "Stefan Drake", and that the page at
   `/activity` does not show an account you would rather keep out of view.

Do not commit this file: move it out of the folder before step 3.
