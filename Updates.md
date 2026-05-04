# **Added Article CMS system, emergency webpage and translation system(skeletal)**
### 5/5/2026___ Author: Kelvin

------------------------------------------------------------------------------- **ARTICLE CMS SYSTEM** -------------------------------------------------------------------------------

**System Architecture & Data Flow**

The CMS follows a Modular Controller-Renderer Pattern. It decouples data management from the UI, allowing us to swap the storage layer without rewriting the interface.  

**1. Feature: Unified CRUD Operations**
The system performs full Create, Read, Update, and Delete operations through a coordinated sequence across several files:  

• Create: Handled in article-editor.html. The article-editor.js script captures form data and Editor.js blocks, then passes a payload to the ArticleController.saveArticle() method in article-controller.js, which assigns a unique ID and persists it to localStorage.(web)  

• Read: Initiated by articles.html. The articles-renderer.js script calls ArticleController.getAllArticles() to retrieve the data array(mock DB, i now know it's a bad choice for data type vs map, but it's just a temp stand-in) and dynamically builds HTML cards for the gallery.  

• Update: Triggered when edit button pressed in article-view.html, setting the "Edit" flag in localStorage. article-editor.js detects this ID on load, fetches the specific article via article-controller.js, and populates the form for modification.  

• Delete: Executed directly from the article-view.html. A call is made to ArticleController.deleteArticle(id), which removes the entry from the global array and triggers a syncStorage() call to update the browser's database.  


2. Feature: Topic-Based Routing & Real-Time Rendering
The gallery(learn tab/articles.html) does not just dump articles into a single list; it sorts them logically using a mapping system:  

• Logic Interaction: articles-renderer.js contains a TOPIC_MAP object that links specific categories (e.g., scam_alert) to their respective HTML container IDs (e.g., topic-stay-safe).  

• The Polling Mechanism: On event trigger(i.e read, write, delete - create not implemented yet), articles-renderer.js clears the existing DOM elements in the topic containers and re-renders them based on the current state of article-controller.js, ensuring the UI is always in sync with the data.  


3. Feature: Content Transformation (JSON to HTML)
Since Editor.js saves content as a JSON object rather than raw HTML, a transformation layer is required:  

   • Interacting Files: article-view.js and article-view.html.  

   • The Process: When a user views an article, article-view.js runs a blocksToHTML() function. This function iterates through the JSON "blocks" and uses a switch statement to return the correct HTML tags (e.g., turning a warning block into a div with blue borders).  

📂 File Interaction Map
To understand how these files "talk" to each other, refer to this dependency structure:  
(Open repo in VS code & Look up File_Manifest.md in NOTES>Article_CMS for Primary responsibility and Index.md in NOTES>Article_CMS for Key interactions)
<img width="813" height="430" alt="Screenshot 2026-05-05 033337" src="https://github.com/user-attachments/assets/bcfca08f-39a2-402f-b92c-d960294be981" />
 

💾 Storage & Data Integrity
• Persistence: Data is stored in localStorage under the key sg_articles_db.  

• XSS Protection: To ensure the safety of our application, article-view.js implements an escapeHtml() utility that sanitizes all user-provided strings before they are injected into the DOM.  

• State Management: The system uses a specific localStorage key, editingArticleId, to track whether the editor should behave in "Create" mode or "Update" mode when a user navigates to the page.

  
------------------------------------------------------------------------ **EMERGENCY WEBPAGE** ----------------------------------------------------------------

Nothing much to be said here....emergency.html accessible via the footer as well as articles in the categories of "scam alert" and "urgent warning". Included in case reader read article already then realize kenna scammed and panic. Telephone numbers are actual numbers and can be called if user selects chat apps such as whatsapp.

----------------------------------------------------------------------- **TRANSLATION SYSTEM** ----------------------------------------------------------------

At the moment, it's hard coded into the i18n.js file for the following: Navigation bar, footer, emergency.html. IMO, it's a very useful feature considering our country's populace, yet it's 'skeletal' at the moment. To be shelved till someone wants to open up discussion for further development or if i have enough time to change it into something more dynamic. 
