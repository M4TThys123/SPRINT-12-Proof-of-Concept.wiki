## Issue Form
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

## Endpoint via Hookbin
### JavaScript Code
```JavaScript
      const url = "https://hookb.in/6Jpom3WKwquLbb031X6E";
      const formEl = document.querySelector("form");
      formEl.addEventListener("submit", async (e) => {
        e.preventDefault();
        const formData = new FormData(formEl);
        const formDataSerialized = Object.fromEntries(formData);
        const jsonObject = {
          ...formDataSerialized,
          sendToSelf: formDataSerialized.sendToSelf ? true : false,
        };
        try {
          const response = await fetch(url, {
            method: "POST",
            body: JSON.stringify(jsonObject),
            headers: {
              "Content-Type": "application/json",
            },
          });
          const json = await response.json();
          console.log(json);
        } catch (e) {
          console.error(e);
          alert("there as an error");
        }
      });
```
### Issue form
![form](https://github.com/M4TThys123/SPRINT-12-Proof-of-Concept/blob/main/docs/afb/form.png)

### Endpoint reponse
![endpoint](/M4TThys123/SPRINT-12-Proof-of-Concept/blob/main/docs/afb/endpioint.png)


## GraphQL Explorer
``` JavaScript
mutation CreateIssue {
  createIssue(
    input: {repositoryId: "MDEwOlJlcG9zaXRvcnkxODc2NzY1MzM", 
      			title: "", 
      			body: ""}
  ) {
    issue {
      number
      title
      body
    }
  }
}
```

## REST API vs GraphQL API
**GraphQL** is een specifieke manier om de tools te gebruiken die we al hebben, het is een specificatie die gebouwd is rondom HTTP hoe je bronnen krijgt en ontvangt van een server.

Normaal gebruik je rest bij de interactie met de server en gebruik je restful endpoints and the HTTP, POST, GET, DELETE & UPDATE.

Maar  **GraphQL** geeft je **1 endpoint.** Doormiddel van een **query** kan je bepalen wat voor data je terug krijgt van een endpoint.

![rest](https://github.com/M4TThys123/SPRINT-12-Proof-of-Concept/blob/main/docs/afb/rest.png)
Bij het callen van de Rest api krijg je extra data me als je een fetch doet. (je moet de api 5x callen voor het eindresultaat, elke keer krijg je alle data terug)

```JavaScript
query {
	authors{
		name
		books {
			name
		}
	}
}
```

![graphql](https://github.com/M4TThys123/SPRINT-12-Proof-of-Concept/blob/main/docs/afb/graphql.png)

Bij graphql stel je een query samen met de exacte data die je nodig hebt, de server gaat die request parsen en dan krijg je exact terug wat je vaagt.

**Geen extra informatie, Alleen waar je naar vraagt**

## main.js
```JavaScript
require("dotenv").config()
const { graphql } = require('@octokit/graphql')

const graphqlWithAuth = graphql.defaults({
    headers: {
        authorization: 'token ' + process.env.TOKEN
    }
})

app.post('/', (request, response) => {
    console.log('posted!')

    graphqlWithAuth(`mutation CreateIssue {
        createIssue(input: {
            repositoryId: "${process.env.REPO}",
            title: "${request.body.title}", 
            body: "${request.body.body}"}) {
                issue {
                    number
                    body
                }
            }
    }`).then(data => {
        console.log(data)
        response.render('pages/index')
    })
})
```