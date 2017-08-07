# Robo Resume
## Description
This app works in both English and Spanish.  The default language is US English.  To switch to US Spanish, simply append _?lang=es_US_ to the end of any URL and refresh the page.  The app will stay in the last chosen language until the user manually switches by appending a lang parameter again, or the app is restarted.  To switch back to English, append _?lang=en_US_. A resource bundle is used to automatically handle the language text. To make this happen, I needed a couple extra Beans in the main app (SessionLocaleResolver and LocaleChangeInterceptor).  I also extended WebMvcConfigurerAdapter, and overrode addInterceptors.  Thymeleaf handles this nicely in the HTML with `th:text="#{[resource bundle key]}`.

This web app allows a user to enter resume details in a form.  Form fields are: first and last name, email, organization, and start and end dates.  The user must enter a first and last name, and a start date. 


## Technologies used


