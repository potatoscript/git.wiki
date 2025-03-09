### **Step 1: Get Your List of Repositories**
Run this command to get all your repositories (**public & private**) using GitHub's API:  
```bash
curl -s -H "Authorization: token YOUR_GITHUB_TOKEN" \
"https://api.github.com/user/repos?per_page=100" | jq -r '.[].ssh_url' > repos.txt
```
- Replace **YOUR_GITHUB_TOKEN** with a **GitHub personal access token** (generated from [GitHub Settings](https://github.com/settings/tokens)).  
- Install `jq` if you don’t have it (`sudo apt install jq` on Linux, `brew install jq` on macOS).  
- This will save all repository SSH URLs in **repos.txt**.

---

### **Step 2: Clone All Repositories with Their Wikis**
Create a script (`clone_all.sh`) to automate cloning:  
```bash
#!/bin/bash

while read -r repo; do
    repo_name=$(basename -s .git "$repo")
    
    echo "Cloning $repo..."
    git clone "$repo"

    wiki_repo="${repo%.git}.wiki.git"
    
    echo "Checking for wiki: $wiki_repo..."
    if git ls-remote "$wiki_repo" &>/dev/null; then
        echo "Cloning wiki for $repo_name..."
        git clone "$wiki_repo"
    else
        echo "No wiki found for $repo_name."
    fi
done < repos.txt
```

---

### **Step 3: Run the Script**
Give the script execution permission and run it:  
```bash
chmod +x clone_all.sh
./clone_all.sh
```
This will:  
✅ Clone all your repositories.  
✅ Check if a wiki exists.  
✅ Clone the wiki if available.  

---

### **Alternative: Using GitHub CLI**
If you have **GitHub CLI (`gh`)** installed, you can do:  
```bash
gh repo list YOUR_USERNAME --limit 100 --json nameWithOwner \
| jq -r '.[].nameWithOwner' | while read repo; do
    gh repo clone "$repo"
    gh repo clone "$repo.wiki" || echo "No wiki for $repo"
done
```