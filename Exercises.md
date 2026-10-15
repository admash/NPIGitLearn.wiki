# Setup, Status & Ignore
### Initialize local repository and create `app.R`
1. Create a folder and initialize Git.
```bash
# 1. Create a project directory and enter it
mkdir shiny-git-demo
cd shiny-git-demo

# 2. Initialize Git tracking inside this folder
git init

# 3. Verify user identity configuration
git config user.name "Your Name"
git config user.email "your.email@example.com"

# 4. Check workspace status (should show: No commits yet, nothing to commit)
git status
```
2. Create a minimal `app.R`
Open a terminal text editor such as nano:
```
nano app.R
```
Paste the following barebones Shiny application code into nano:

```R
library(shiny)

ui <- fluidPage(
  titlePanel("Old Faithful Eruption Explorer"),
  sidebarLayout(
    sidebarPanel(
      sliderInput(
        inputId = "bins",
        label = "Number of Bins:",
        min = 5,
        max = 50,
        value = 20
      )
    ),
    mainPanel(
      plotOutput(outputId = "distPlot")
    )
  )
)

server <- function(input, output) {
  output$distPlot <- renderPlot({
    x <- faithful$waiting
    bins <- seq(min(x), max(x), length.out = input$bins + 1)
    
    hist(
      x,
      breaks = bins,
      col = "steelblue",
      border = "white",
      xlab = "Waiting time to next eruption (mins)",
      main = "Histogram of Waiting Times"
    )
  })
}

shinyApp(ui = ui, server = server)
```

Save and exit nano:
* Press Ctrl + O, then press Enter to save.
* Press Ctrl + X to exit.

### Stage and commit
```bash
# Check status to see untracked app.R
git status

# Stage app.R
git add app.R

# Create initial commit
git commit -m "Initial commit: Barebone Shiny Old Faithful app"

# View commit history
git log --oneline
```

### Connect to remote and push as a branch

```bash
git remote add origin https://github.com/admash/NPIGitLearn.git

# Verify remote configuration
git remote -v
```

Create a feature branch

```bash
# Replace 'USERNAME' with your GitHub handle or name
git switch -c feature/USERNAME-shiny-app

# Confirm active branch (marked with an asterisk)
git branch
```
Push the branch to GitHub
```bash
# Push branch and configure tracking with -u
git push -u origin feature/USERNAME-shiny-app
```
Verify on GitHub: navigate to admash/NPIGitLearn and locate your new branch under the branch dropdown.

### Untrack files and set up `.gitignore`

_"Accidentally"_ track a temporary file
```bash
# Create dummy files
touch .env .Rhistory

# Check status
git status

# Accidentally stage and commit .env
git add .env
git commit -m "Add environment configuration"
```
Remove .env from tracking without deleting it from your local filesystem:

```bash
git rm --cached .env

# Verify: .env is marked for deletion in staging, but still exists on disk
git status
```
Add some exceptions to .gitignore, for example using nano:
```bash
nano .gitignore
```
Add the following lines in the editor:
```
.Rhistory
.RData
.Ruserdata
.Rproj.user/
.env
```
Save and exit.

Commit and push the fix:
```bash
git add .gitignore
git commit -m "Untrack .env and configure .gitignore"
git push
```

# Making Changes, Checking Diff & Discarding
## Code Change: Add User Controls

In app.R, update the UI and Server to allow selecting bar colors:

```R
# In UI (inside sidebarPanel): add a comma after sliderInput(...), then add selectInput:
      sliderInput(
        inputId = "bins",
        label = "Number of Bins:",
        min = 5,
        max = 50,
        value = 20
      ),
      selectInput(
        inputId = "bar_col",
        label = "Bar Color:",
        choices = c("Steel Blue" = "steelblue", 
                    "Forest Green" = "forestgreen", 
                    "Coral" = "coral")
      )

# In Server (inside renderPlot): replace col = "steelblue" with input$bar_col:
    hist(
      x,
      breaks = bins,
      col = input$bar_col,
      border = "white",
      xlab = "Waiting time to next eruption (mins)",
      main = "Histogram of Waiting Times"
    )
```

1. Inspect unstaged changes
```
git diff
```

2. Stage changes and check staged diff
```
git add app.R
git diff --staged
```

3. Practice unstaging without losing code (Tutorial Step 6)
```
git restore --staged app.R
git status
```

4. Re-stage and commit
```
git add app.R
git commit -m "Add color picker input to sidebar"
```

5. Practice discarding broken working changes (Tutorial Step 11)
Intentionally introduce a syntax error in app.R (e.g., remove a closing parenthesis)
Discard the local broken edit:
```
git diff
git restore app.R
```

# Branching & Merging
Branch 1: feature-stats

```bash
# Start from main
git switch main

# Create and switch to feature-stats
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
Git will alert you to a conflict in app.R. Open app.R in nano.
Conflict will look like this:
```
<<<<<<< HEAD
    plotOutput("distPlot"),
    tableOutput("statsTable")
=======
    plotOutput("distPlot"),
    helpText("Data collected from Yellowstone National Park.")
>>>>>>> feature-theme
```

Resolve the conflict by keeping both additions (and ensuring commas are placed properly):

``` 
plotOutput("distPlot"),
    tableOutput("statsTable"),
    helpText("Data collected from Yellowstone National Park.")
```

Save and exit nano. Finalize the merge:
```bash
git add app.R
git commit -m "Resolve merge conflict between stats table and help text"
# Clean up merged feature branches (delete the branches)
git branch -d feature-stats feature-theme
```
