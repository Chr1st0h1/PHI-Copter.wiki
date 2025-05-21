To remove a file from the main branch on GitHub, follow these steps:

1. Clone the repository (if you haven't already):

```sh
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

2. Switch to the main branch:

```sh
git checkout main
```

3. Remove the file:

```sh
git rm path/to/your-file
```

4. Commit the change:

```sh
git commit -m "Remove unnecessary file"
```

5. Push the change to GitHub:

```sh
git push origin main
```

Alternatively, you can delete the file directly on GitHub by navigating to the file in the main branch, clicking the trash can (Delete) icon, and committing the change via the web interface.

Let me know if you need step-by-step guidance for your specific repository or a particular file!