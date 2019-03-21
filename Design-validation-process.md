# If a ticket needs a validation from the design team we need to follow some steps.

> Note that those steps are reserved to internal maintainers (team members) only. Those process can't be achieved by external colaborators.

#### Developer's steps

* When you are done with your ticket, you can push your changes (or PR if you work from a fork) to the `topic` branch associated.
* After all checks has passed, you will need to add a comment with the circleCI artifact url :

    - Go to circleCI build that runs your topic branch :
        
        ![](./images/circleci_artifacts.png)
    
    - Save the link of `ferui/index.html` file :
    
        ![](./images/circleci_copy_build_link.png)

    - The URL should looks like this URL : (note that the `BUILD_ID` will change).
    
    ```
    https://{BUILD_ID}-155837827-gh.circle-artifacts.com/0/ferui/index.html
    ```

* Then update the corresponding ticket by adding @mathieupkf as assignee then add the label : `Design checking`.

![Add label process](./images/issue_add_label.png)

#### Designer's steps

* When the designer is notified, he will test your demo through the link you provided.

* If he is **not happy** with your work, he will put a comment to the ticket explaining the issues and what is to be fix, then he will replace the `Design checking` label by `Design validation failed`. He will **NOT** remove himself from the assignee list.
 
* If he **validate** your work, he will then replace the `Design checking` label by `Design validated`. He will also remove himself to the assignee list and assign the ticket to @JoMas971 if he's not already assigned to the ticket.

#### Admin's steps

* Once the designer is ok with your work, the admin in charge will check it and if it's all good, he'll merge your branch/PR to master which will close the issue.
