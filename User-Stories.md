## Auth
   * ### Signup
     #### As an unauthorized user I want to create an account so I can use app services.
     ##### Questions
     * Username and email signup?
       * The user will enter both email and username to signup.
     * Password Confirmation?
       * The user will be required to confirm password on signup.
     * Where does user redirect on signup?
       * User will be redirected to sampler page. 
     * Username or Email already exist? 
       * Form error stating the credentials are already used by another account.
     * Incorrect password confirmation? 
       * Form error stating password fields do not match. 
     ##### Acceptance Criteria 
     1. Given I am a user who has yet to sign up
        * When I click on `signup` button in navigation
        * A modal will pop up, presenting a form to sign up.
     2. Given I am a user who is trying to make an account
        * When I fill the form with email or user name that already exist,
        * Errors will appear
      3. Given than I am a user who is trying to make an account
         * When I fill the form with passwords shorter than six characters or mismatched passwords
         * A minimum length or password match error will appear
      4. Given I am a user who has just pressed `submit` on sign up form
         * I will be redirected to a sampler page
      5. Given I am a user who has just signed up
         * When I refresh a page
         * My login persists
   * ### Login
     #### As an an unauthorized user, I want to log into my account so I may use the services.
     ##### Questions
     * How will a user login?
       * The user will enter username/email and password to login.
     * Where will user redirect on login?
       * The user will redirect to the sampler page.
     * What happens if authentication fails?
       * Error will show in form stating that credentials did not match.
     ##### Acceptance Criteria
     1. Given I am an unauthorized user
        * When I click login button
        * A modal will pop up a form prompting me to enter my credentials and submit 
     2. Given I am not logged in
        * If I enter invalid credentials
        * An error will notify me `User/Email or password provided do not match. Please try again.`
     3. Given I have just provided valid credentials and submit login
        * I will be redirected to the sampler page
     4. Given I am a user who has just signed up
        * When I refresh a page
        * My login persists
   * ### Logout
     #### As an authorized user I want to be able to log out of the website so my information and privileges are protected from other device users. 
     ##### Questions
     * How can a user log out?
       * Logout button on navbar
     * Where will user redirect on logout?
       * User will redirect to home page 
     ##### Acceptance Criteria
     1. Given I am a logged in user
        * From any page on the site
        * I will have access to the logout button.
     2. Given I am a logged in user 
        * When I click `Log out`
        * I will be redirected to `/`
   * ### Demo User
     #### As an unauthorized user, I want to be able to demo mySampler functionality by loging in with demo credentials. 
     ##### Questions
     * Where does a user log in as demo?
       * from within the login modal form
     * Where can I find the demo user credentials?
       * clicking `Demo` on login modal will present user with valid demo log in credentials
     * What functionality will a demo user have?
       * The demo user can:
         1. start, stop, and edit a sequencer
         2. Select preset sequences 
         3. Add preset effects
         4. Add/remove the second demo user as a friend
         5. Bonus: message the second demo user 
         6. None of the above states will save 
## Samples
   * ### Load samples
     #### As an authorized user, I want to be able to use audio data within the sampler.
     ##### Questions
     * Where does a user upload a sample?
       * from the sampler page 
     * How does a user upload a sample?
       * Click on any one of the eight sample pads and select a .wav or .mp3 file. 
     * How will I know my upload is successful?
       * The pad will highlight red when sample is loaded and the corresponding sequence row will become enabled. 
     * Can I change my sample? 
       * a user will be able to replace samples, and delete samples.
     ##### Acceptance Criteria
     1. Given I am a logged in user
        * when I click one of the pads to load a sample
        * I will be prompted to select a .wav or .mp3 for upload
     2. Given I am a user who has uploaded a file
        * I can expect to be able to see the pad turn red
        * I can also expect the corresponding row in the sequencer to be clickable
     3. Given I have a sample loaded
        * when I select again
        * I will be prompted to change or delete sample
   * #### change/delete samples
     ##### Questions  
     * How can I change a sample? 
       * A user can hover over click the option to upload a new sample to replace the old one.
     * How can I remove the sample?
       * A user can hover over and click the option to remove the sample from play. 
     ##### Acceptance criteria
     1. Given I am a user who wants to change the loaded sample
        * when I hover over the sample pad
        * a box will display an option to replace the sample
     2. Given that I am a user who wants to delete a loaded sample
        * when I hover over the sample pad
        * a box will display an option to delete the sample 
## Sequence
   * ### Load Sequence 
     #### As an authorized user I want to be able to arrange my samples in a sequence.
     ##### Questions
     * How can I load a sequence? 
       * from a drop down a user will be able to select from preset sequences
     * Will there be predefined sequences? 
       * Yes
     ##### Acceptance criteria
     1. Given I am a logged in user
        * When I select a piece of sequence data
        * It will load the state of the sequence 
     2. Given I am a a logged in user who hasnt made any sequences yet
        * when I open the drop down to see the sequences
        * I will see a few preset sequences to choose from
   * ### Save Sequence
     #### As an authorized user, I want to be able to save sequences that I have made. 
     ##### questions
     * How can I make a sequence? 
       * click any button in the grid to set state to play. 
     * How can I Save the sequence data? 
       * Click save and add a title to the sequence
     * How do I access my new saved sequence? 
       * select from the sequence drop down
     ##### acceptance criteria 
     1. Given I am a logged in user, 
        * I can make changes to a sequence
     2. Given I have made changes to a sequence
        * when I hit save
        * a put request will modify the existing data, or a new sequence data will be made.
     3. Given I have made just saved my sequence
        * saved sequences will be shown in drop down for later use.
## Friends
   * ### Find friend
     #### when I search for my friend Ill be able to find them
     ##### Questions
     * How can I find my friend? 
       Search for them in the search bar or enter their username as a param in url
   * ### Add friend
     #### When an authorized user goes to a different profile, I will be able to add them as my friend. 
     ##### Questions
     * How do I add a friend? 
       * I go to their profile and add them
   * ### profile activity
     #### when I go to my friends profile ill be able to see all the samplers theyve made public
     ##### Questions
     * When I go to my friends page can I play their samplers and sequences? 
       * Yes
     * Will I be able to see ALL of their Samplers and sequences? 
       * only if that user has listed them publicly 
   * ### remove friend 
     #### user will be able to remove friends
* ## Effects
* ## Bonus: messaging 
   
  
     
     

        
          