<style>
    .sidebar {
        height: 100%;
        width: 250px;
        position: fixed;
        top: 0;
        left: 0;
        background-color: #f8f9fa;
        overflow-x: hidden;
        padding-top: 20px;
        border-right: 1px solid #e7e7e7;
    }

    .sidebar a {
        padding: 10px 15px;
        text-decoration: none;
        font-size: 18px;
        color: #333;
        display: block;
        transition: 0.3s;
    }

    .sidebar a:hover {
        background-color: #ddd;
        color: #007bff;
    }

    .sidebar h2 {
        text-align: center;
        color: #007bff;
        margin-bottom: 20px;
    }

    .main-content {
        margin-left: 270px;
        padding: 20px;
    }

    .footer-container {
        background-color: #f8f9fa;
        padding: 20px;
        text-align: center;
        border-top: 1px solid #e7e7e7;
        margin-top: 20px;
    }
</style>

<div class="sidebar">
    <h2>Watsus Wiki</h2>
    <a href="#project-overview">Project Overview</a>
    <a href="#vision">Vision</a>
    <a href="#goals">Goals</a>
    <a href="#user-stories">User Stories</a>
    <a href="#tools-requirements">Tools & Requirements</a>
    <a href="#user-experience">User Experience</a>
    <a href="#personas">Personas</a>
    <a href="#competitive-analysis">Competitive Analysis</a>
    <a href="#technical-to-do">Technical To-Do List</a>
    <a href="#storage">Storage</a>
    <a href="#bonus">Bonus Features</a>
    <a href="#goal-for-today">Goal for Today</a>
    <a href="#contact">Contact</a>
</div>

<div class="main-content">
    <h1 id="project-overview">📈 Project Overview</h1>
    <p>
        Project Name: Watsus - Help users find what's sustainable<br>
        Product Manager: Jean Noubeyo Noubeyo<br>
        Team Members: William Sokol, Chidinma, Claire
    </p>

    <h2 id="vision">🌟 Vision</h2>
    <p>
        Create a two-sided marketplace where users can rent or sell event-specific clothing (e.g., wedding dresses, pageant gowns) and buy or rent second-hand clothes. The platform aims to help users afford high-quality clothing for special occasions and reduce clothing waste by facilitating the resale and rental of underused items.
    </p>

    <h2 id="goals">🎯 Goals</h2>
    <p>
        Create a shop utilizing user-generated images and form fields, searchable for ethnic clothing (e.g., African clothes).<br>
        Develop a database for images of clothes with classification capabilities to extract fabric types, colors, and patterns.<br>
        Implement image recognition using convolutional methods to extract information and represent cuts as vectors, building segmentation models.<br>
        Create an exchange platform enabling users to trade items to afford new ones.<br>
        Help users discover small businesses that make similar items.<br>
        Enable users to get rid of excess unwanted items easily.
    </p>

    <h2 id="user-stories">📝 User Stories</h2>
    <p>
        As a user, I want to find affordable items for events I need to attend (e.g., weddings, pageants) by paying a fee or trading items I no longer need.<br>
        As a user, I want to easily search for ethnic clothing (e.g., African clothes) using user-generated images and form fields.<br>
        As a user, I want to upload images of my clothing items and have them classified by fabric, color, and pattern for better searchability.<br>
        As a user, I want to discover small businesses that offer similar items to what I’m looking for.<br>
        As a user, I want to get rid of my unwanted items and potentially trade them for items I need.
    </p>

    <h2 id="tools-requirements">🛠️ Tools and Requirements</h2>
    <p>
        <strong>Database:</strong><br>
        Store images of clothing items.<br>
        Classify items to extract fabric and cuts (e.g., light blue, color, and pattern).<br>
        Use convolutional methods to illustrate cuts and represent them as vectors.<br>
        Build segmentation models for precise classification.<br>
        <strong>Storage:</strong><br>
        Develop an exchange platform for item trade.<br>
        <strong>Image Recognition:</strong><br>
        Utilize the camera app to find items based on existing data.<br>
        Limit searches to relevant items.<br>
        Help users discover small businesses that make similar items.<br>
        <strong>Search:</strong><br>
        Scrap items from the reuse/resale market.<br>
        Create a searchable database of 1 billion pieces of clothing.
    </p>

    <h2 id="user-experience">🎨 User Experience</h2>
    <p>
        <a href="Figma Design Link" target="_blank">Figma Prototype</a>
    </p>

    <h2 id="personas">👥 Personas</h2>
    <p>
        <strong>Primary Users:</strong><br>
        Individuals needing clothing for special events.<br>
        People looking to sell or rent out their gently used clothing items.<br>
        <strong>Secondary Users:</strong><br>
        Small businesses offering unique clothing items.<br>
        Users looking to trade items they no longer need.
    </p>

    <h2 id="competitive-analysis">🕵️ Competitive Analysis</h2>
    <p>
        [Insert competitive analysis details here]
    </p>

    <h2 id="technical-to-do">🔧 Technical To-Do List</h2>
    <p>
        <strong>Image Classification:</strong><br>
        Find similar items.<br>
        Auto-categorize items.<br>
        Create vector embeddings for clothing images.<br>
        Label certain areas by category name.<br>
        <strong>Photo Entries:</strong><br>
        Implement a photo upload system.<br>
        Create a photo PSQL database.<br>
        <strong>Public Website Development:</strong><br>
        William Sokol will lead the development.<br>
        <strong>Prototype Development:</strong><br>
        Chidinma:<br>
        Create a dashboard prototype.<br>
        Show the flow of how pictures will be saved with descriptions and prices.<br>
        Demonstrate how items will be searched for.<br>
        Develop an MVP pitch deck.<br>
        <strong>Dataset and Embeddings:</strong><br>
        Claire:<br>
        Find a dataset with images.<br>
        Create image embeddings.<br>
        Develop a search function for images from the embeddings.
    </p>

    <h2 id="storage">📦 Storage</h2>
    <p>
        TBD: Define storage solutions for the platform.
    </p>

    <h2 id="bonus">🎁 Bonus</h2>
    <p>
        Additional Features:<br>
        Explore integration of vector edges for enhanced image recognition.
    </p>

    <h2 id="goal-for-today">🎯 Goal for Today</h2>
    <p>
        Begin the creation of the shop with user-generated images and searchable form fields for ethnic clothing (e.g., African clothes).
    </p>

    <h2 id="contact">Contact</h2>
    <p>
        Follow us on:
        <a href="https://twitter.com/yourproject" target="_blank">Twitter</a> |
        <a href="https://www.facebook.com/yourproject" target="_blank">Facebook</a> |
        <a href="https://www.linkedin.com/in/yourproject" target="_blank">LinkedIn</a>
    </p>
    <p>
        Contact us at <a href="mailto:support@example.com">support@example.com</a>
    </p>
    <p>
        &copy; 2024 Watsus. All rights reserved.
    </p>
</div>
