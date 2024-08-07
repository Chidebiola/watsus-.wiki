<style>
    .footer-container {
        background-color: #f8f9fa;
        padding: 20px;
        text-align: center;
        border-top: 1px solid #e7e7e7;
        position: relative;
        margin-top: 20px;
    }

    .floating-icons {
        position: fixed;
        top: 50%;
        right: 20px;
        transform: translateY(-50%);
        display: flex;
        flex-direction: column;
        animation: float 2s ease-in-out infinite;
    }

    .floating-icons a {
        margin: 10px 0;
        text-decoration: none;
    }

    .floating-icons img {
        width: 32px;
        height: 32px;
        transition: transform 0.3s;
    }

    .floating-icons img:hover {
        transform: scale(1.2);
    }

    .back-to-top {
        position: fixed;
        bottom: 20px;
        right: 20px;
        background-color: #007bff;
        color: white;
        padding: 10px 20px;
        border-radius: 50%;
        text-align: center;
        text-decoration: none;
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        transition: background-color 0.3s;
    }

    .back-to-top:hover {
        background-color: #0056b3;
    }

    @keyframes float {
        0% {
            transform: translateY(-50%) translateX(0);
        }
        50% {
            transform: translateY(-50%) translateX(10px);
        }
        100% {
            transform: translateY(-50%) translateX(0);
        }
    }
</style>

<div class="footer-container">
    <p>
        <strong>📈 Project Overview</strong><br>
        Project Name: Watsus - Help users find what's sustainable<br>
        Product Manager: Jean Noubeyo Noubeyo<br>
        Team Members: William Sokol, Chidinma, Claire
    </p>
    <p>
        <strong>🌟 Vision</strong><br>
        Create a two-sided marketplace where users can rent or sell event-specific clothing (e.g., wedding dresses, pageant gowns) and buy or rent second-hand clothes. The platform aims to help users afford high-quality clothing for special occasions and reduce clothing waste by facilitating the resale and rental of underused items.
    </p>
    <p>
        <strong>🎯 Goals</strong><br>
        Create a shop utilizing user-generated images and form fields, searchable for ethnic clothing (e.g., African clothes).<br>
        Develop a database for images of clothes with classification capabilities to extract fabric types, colors, and patterns.<br>
        Implement image recognition using convolutional methods to extract information and represent cuts as vectors, building segmentation models.<br>
        Create an exchange platform enabling users to trade items to afford new ones.<br>
        Help users discover small businesses that make similar items.<br>
        Enable users to get rid of excess unwanted items easily.
    </p>
    <p>
        <strong>📝 User Stories</strong><br>
        As a user, I want to find affordable items for events I need to attend (e.g., weddings, pageants) by paying a fee or trading items I no longer need.<br>
        As a user, I want to easily search for ethnic clothing (e.g., African clothes) using user-generated images and form fields.<br>
        As a user, I want to upload images of my clothing items and have them classified by fabric, color, and pattern for better searchability.<br>
        As a user, I want to discover small businesses that offer similar items to what I’m looking for.<br>
        As a user, I want to get rid of my unwanted items and potentially trade them for items I need.
    </p>
    <p>
        <strong>🛠️ Tools and Requirements</strong><br>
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
    <p>
        <strong>🎨 User Experience</strong><br>
        <a href="Figma Design Link" target="_blank">Figma Prototype</a>
    </p>
    <p>
        <strong>👥 Personas</strong><br>
        <strong>Primary Users:</strong><br>
        Individuals needing clothing for special events.<br>
        People looking to sell or rent out their gently used clothing items.<br>
        <strong>Secondary Users:</strong><br>
        Small businesses offering unique clothing items.<br>
        Users looking to trade items they no longer need.
    </p>
    <p>
        <strong>🕵️ Competitive Analysis</strong><br>
        [Insert competitive analysis details here]
    </p>
    <p>
        <strong>🔧 Technical To-Do List</strong><br>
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
    <p>
        <strong>📦 Storage</strong><br>
        TBD: Define storage solutions for the platform.
    </p>
    <p>
        <strong>🎁 Bonus</strong><br>
        Additional Features:<br>
        Explore integration of vector edges for enhanced image recognition.
    </p>
    <p>
        <strong>🎯 Goal for Today</strong><br>
        Begin the creation of the shop with user-generated images and searchable form fields for ethnic clothing (e.g., African clothes).
    </p>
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

<div class="floating-icons">
    <a href="https://twitter.com/yourproject" target="_blank">
        <img src="https://cdn-icons-png.flaticon.com/512/733/733579.png" alt="Twitter">
    </a>
    <a href="https://www.facebook.com/yourproject" target="_blank">
        <img src="https://cdn-icons-png.flaticon.com/512/733/733547.png" alt="Facebook">
    </a>
    <a href="https://www.linkedin.com/in/yourproject" target="_blank">
        <img src="https://cdn-icons-png.flaticon.com/512/733/733561.png" alt="LinkedIn">
    </a>
</div>

<a href="#top" class="back-to-top">↑</a>
