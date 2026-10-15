# Setup, Status & Ignore
Simulate RStudio saving local artifacts or environment files into the workspace:

```bash
# User accidentally creates local cache/history
touch .Rhistory .env

# Check status: shows untracked files
git status

# User accidentally stages .env
git add .env
git commit -m "Add env settings"

# FIX: Remove from Git tracking without deleting local disk copy
git rm --cached .env
```

Open the .gitignore file using any editor, e.g. nano:
```
nano .gitignore
```
Type or paste the ignore patterns into the editor:
```
.Rhistory
.RData
.Ruserdata
.Rproj.user/
.env
```

Save and exit, e.g. in nano: 
* Press Ctrl + O (WriteOut) to save. 
* Press Enter to confirm the filename (.gitignore).
* Press Ctrl + X to exit the editor.

```
git add .gitignore
git commit -m "Untrack .env and add R/environment artifacts to .gitignore"
```


# Making Changes, Checking Diff & Discarding
## Code Change: Add User Controls

In app.R, update the UI and Server to allow selecting bar colors:

```
# In UI (sidebarPanel): add a color selector below the slider
selectInput("bar_col", "Bar Color:",
            choices = c("Steel Blue" = "steelblue", 
                        "Forest Green" = "forestgreen", 
                        "Coral" = "coral"))

# In Server: update renderPlot to use input$bar_col
hist(x, breaks = bins, col = input$bar_col, border = "white",
     xlab = "Waiting time to next eruption (mins)",
     main = "Histogram of Waiting Times")
```

### 1. Inspect unstaged changes
```
git diff
```

### 2. Stage changes and check staged diff
```
git add app.R
git diff --staged
```

### 3. Practice unstaging without losing code (Tutorial Step 6)
```
git restore --staged app.R
git status
```

### 4. Re-stage and commit
```
git add app.R
git commit -m "Add color picker input to sidebar"
```

### 5. Practice discarding broken working changes (Tutorial Step 11)
Intentionally introduce a syntax error in app.R (e.g. remove a closing parenthesis)
Discard the local broken edit:
```
git restore app.R
```

# Branching & Merging
Branch 1: feature-stats

```bash
git switch -c feature-stats
```

Update app.R to complete the summary table feature:
```R
# In UI mainPanel:
mainPanel(
  plotOutput("distPlot"),
  tableOutput("statsTable")
)

# In Server:
output$statsTable <- renderTable({
  data.frame(
    Metric = c("Mean Waiting", "Median Waiting", "Sample Size"),
    Value = c(mean(faithful$waiting), median(faithful$waiting), nrow(faithful))
  )
})
```

```bash
git add app.R
git commit -m "Add summary stats table beneath plot"
```

Branch 2: feature-theme (Creates a Merge Conflict)
```bash
# Switch back to main
git switch main

# Create a parallel branch
git switch -c feature-theme
```
Update the mainPanel layout in app.R on this branch:
```R
# In UI mainPanel:
mainPanel(
  plotOutput("distPlot"),
  helpText("Data collected from Yellowstone National Park.")
)
```

```bash
git add app.R
git commit -m "Add explanatory help text under plot"
```

Merge & Resolve Conflict
```bash
git switch main
git merge feature-stats  # Fast-forward or clean merge

git merge feature-theme  # Triggers a MERGE CONFLICT in app.R
```

Conflict in app.R will look like this:
```
<<<<<<< HEAD
    plotOutput("distPlot"),
    tableOutput("statsTable")
=======
    plotOutput("distPlot"),
    helpText("Data collected from Yellowstone National Park.")
>>>>>>> feature-theme
```

Resolution in app.R (choose one of the lines you want to keep):

``` 
plotOutput("distPlot"),
    tableOutput("statsTable"),
    helpText("Data collected from Yellowstone National Park.")
```

```bash
git add app.R
git commit -m "Resolve merge conflict between stats table and help text"
git branch -d feature-stats feature-theme
```
