# Frontend Routes
### Organization for Frontend Components
- Root
   - App
      - NavTopBar
         - NavLinks (will change based on logged in status)
      - Main Component
      - LeftNavBar †
         - ContactLinks (my Github, AngelList, LinkedIn, etc.)

† only visible when Logged In

***

The components below will be rendered within the App component as the Main Component. 

### If there is NOT a Current User the following Components will be visible:
- / (home)
   - NavLinks will contain site home button, Log In button, and Sign Up button
   - emailSignUpBar (user can input email and will be taken to sign up form with email pre-filled)
- /login
   -LoginForm (will not include Google. Apple, etc. login alt's)
- /signup
   -SignUpForm (almost identical to LoginForm except it consists of two pages)

***

### If there IS a Current User the following Components will be visible:
-/userhome
   - BoardsIndex
      - BoardsIndexItem
-/boards/:boardId
   - List
      - ListItem
-/cards/:cardId
   - Card (as a modal)
      - CommentBar
      - CommentsIndex
-/:username/cards
   - CardsIndex
      - CardItem (clicking on a cardItem takes you to /cards/:cardId)
-/:username/account
   - AccountHeader (consists of Full Name and Username)
   - AccountOptions
   