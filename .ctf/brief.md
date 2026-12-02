## Your accounts

| Service | Username | Password |
| --- | --- | --- |
| Gitea | `alice` | `alice` |
| Jenkins | — | — |

Each service has its own accounts: `alice` is a Gitea account (write on `Wonderland/mock-turtle`,
but `main` is protected) and doesn't exist in Jenkins, which you don't start with. The machines'
addresses (`gitea`, `jenkins`) are on the lab page once it's running.

Clone the repository with your Gitea account:

```
git clone http://alice:alice@<gitea address>/Wonderland/mock-turtle.git
```
