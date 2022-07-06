```HTML
<form id="createGitHubissue" action="http://localhost:3000/" method="post">
    <!-- Title -->
    <section class="title">
        <input type="text" name="title" id="title" placeholder="Title">
    </section>

    <textarea name="body" id="body" placeholder="Leave a comment" aria-label="Comment body" dir="auto" style="max-height: 457px; height: 198px;"></textarea>

    <!-- Submit Button -->
    <section class="flex btn-wrapper">
        <!-- <button type="submit" class="submit btn">Submit new issue</button> -->
    <input type="submit" class="submit btn" value="Submit new issue">
        
    </section>
</form>
```