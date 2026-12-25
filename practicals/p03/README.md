# P3: Version a 1 GB dataset with DVC and pull it in CI

**Request from Kavya Iyer, Head of Model Risk, Saffron Abacus Credit**

> The auditors asked a simple question: which exact data trained the model we used in October? We could not answer. The file had been overwritten twice, and it is far too big for Git. From today, every dataset we train on must be versioned: a small pointer in Git, the data itself in storage, and anybody (including our CI) must be able to get back the exact same bytes.

| | |
|---|---|
| Syllabus | Practical 3: DVC on a multi-GB dataset, push to a remote, pull elsewhere |
| CO | CO2 |
| Time | 2 hours |
| You finish when | `lab check p03` shows every gate as PASS |
| Demo video | on the course page when it is ready |

## What you learn

- **Git is for code, not for big data.** A 1 GB file in Git makes every clone slow and stays in the history for ever.
- **DVC (Data Version Control)** splits a dataset in two. The data goes to a **cache** on your machine and then to a **remote** storage. Git keeps only a tiny **pointer file** (`.dvc`) with the file's **MD5 hash** and size.
- An **MD5 hash** is a 32-character fingerprint of a file. Change one byte and the hash changes completely, so two files with the same hash are the same file.
- Because a commit pins both the code and the data hash, anybody who checks out that commit and runs `dvc pull` gets byte-for-byte the same data. Going back to an old version is `git checkout` of the old pointer followed by `dvc checkout`.
- **Azure Blob Storage** is Microsoft's cloud storage for files. A **storage account** holds **containers** (folders), and DVC keeps your data in one container. **Azure for Students** gives you free credit with your college email, with no card.
- A **secret** is a value GitHub keeps hidden and gives to a workflow at run time. Keys never go into a file in Git.

## Core (everyone)

### 1. Bring in this week's guide and see your values

```bash
lab start p03
lab variant
```

The P3 line tells you **your** number of rows, your seed and your drift. Every student's dataset is different, so every student's MD5 is different.

### 2. Install DVC

```bash
pip install "dvc[azure]==3.67.1"
dvc --version
```

### 3. Generate version 1 of your dataset

Copy the **v1** command from `lab variant`. For roll 98 it is:

```bash
python -m loanrisk.generate --rows 18250000 --seed 3098 --out data/raw/loans_big.csv
ls -lh data/raw/
```

It takes about a minute and writes a file of about 1 GB. Try `git add data/raw/loans_big.csv`: Git refuses, because `.gitignore` already keeps CSV files out of Git.

### 4. Create your Azure storage and copy its key

You do this once, in the browser. The **Azure setup guide** (`manual/P3_Azure_Setup_Guide.pdf` in the starter repository, and on the course page) shows every screen below with a picture. If Azure does not accept your sign-up, skip to **No Azure account?** at the end of this guide.

1. Open [azure.microsoft.com/free/students](https://azure.microsoft.com/free/students), click **Start free** and sign in with your **ICEM email**. Finish the student verification. No card is needed.
2. Open [portal.azure.com](https://portal.azure.com). On the home page click **Storage accounts**. If you see **You're almost there!**, click **Refresh**. Click **+ Create**.
3. Fill in the **Basics** tab:
   - **Subscription:** Azure for Students
   - **Resource group:** click **Create new**, type `mlops-lab`, click **OK**
   - **Storage account name:** `saffron` + your roll number + your initials, all lowercase, for example `saffron98tm`. Only letters and digits, 3 to 24 characters. If the name is taken, add another letter.
   - **Region:** (Asia Pacific) East Asia
   - **Primary service:** Azure Blob Storage or Azure Data Lake Storage
   - **Primary workload:** leave it empty
   - **Performance:** Standard
   - **Redundancy:** change it to **Locally redundant storage (LRS)**. The form starts on GRS, which costs twice as much.
4. Click **Review and create** at the bottom. Wait until the page stops saying *Validating*, then click **Create**. After about a minute you see **Your deployment is complete**: click **Go to resource**.
   If you see **Validation failed** and the details say **RequestDisallowedByAzure**, your subscription does not allow that region. Find the regions it allows: type **Policy** in the search box at the top, open **Policy**, then **Assignments**, then **Allowed resource deployment regions**; the **Parameters** tab lists them. Close the storage form with the **X** at the top right, click **+ Create** again (the resource group `mlops-lab` now exists, so choose it from the list), and pick one of the allowed regions.
5. In the left menu open **Data storage**, then **Containers**. Click **+ Add container**, type `dvc` as the name, and click **Create** at the bottom of the panel.
6. In the left menu open **Security + networking**, then **Access keys**. Under **key1**, click **Show** next to **Connection string**, then the copy icon at the end of the box. Treat it like a password: anybody with it can read and delete your storage.

Your 2 GB of data uses only a few cents of your credit each month.

### 5. Tell DVC where the storage is

Replace `<account>` with your storage account name (for example `saffron98tm`):

```bash
dvc init
dvc remote add -d storage azure://dvc
dvc remote modify storage account_name <account>
cat .dvc/config
```

`azure://dvc` means the container `dvc` in your storage account.

**Started P3 on DagsHub before the change?** Your repository already has a DVC remote and the old DagsHub token. In place of the first block above run these lines (with your account name), then give DVC the key as below:

```bash
rm -f .dvc/config.local
dvc remote add -d -f storage azure://dvc
dvc remote modify storage account_name <account>
```

`-f` replaces the DagsHub remote. Removing `.dvc/config.local` deletes the old token; DVC refuses to start while it is still there. Your versions are not in Azure yet, so push each one again, then replace your `data.yml` with the one in step 8 and do step 9:

```bash
git log --oneline -- data/raw/loans_big.csv.dvc
git checkout <v1-commit> -- data/raw/loans_big.csv.dvc
dvc checkout && dvc push
git checkout HEAD -- data/raw/loans_big.csv.dvc
dvc checkout && dvc push
```

If `dvc checkout` says a file is missing from the cache, run that version's command from `lab variant`, then `dvc commit -f data/raw/loans_big.csv.dvc` and `dvc push`. Now give DVC the key. The first line asks for the connection string without showing it: paste it and press Enter (nothing appears on the screen, which is normal). `--local` writes it into `.dvc/config.local`, a file DVC never lets Git commit:

```bash
read -s -p "Connection string: " KEY; echo
dvc remote modify --local storage connection_string "$KEY"
```

Typing the key straight into a command would leave it in your shell history; `read -s` does not.

### 6. Track the file

```bash
dvc add data/raw/loans_big.csv
cat data/raw/loans_big.csv.dvc
```

The pointer file holds the `md5` and the `size` of your data. Write the MD5 in your notebook. DVC has copied the data into `.dvc/cache`. The CSV itself stays out of Git because `.gitignore` already lists `data/**/*.csv`.

### 7. Push the data, then the pointer

```bash
dvc push
```

About two minutes later (`1 file pushed`) the data is in your Azure storage. In the portal, open your storage account, **Containers**, `dvc`: it now holds a folder `files` with your data inside. Now commit only the small files:

```bash
git add .gitignore .dvc/config .dvc/.gitignore .dvcignore data/raw/loans_big.csv.dvc
git commit -m "P3: track the 1 GB dataset with DVC (version 1)"
git push
```

Your GitHub repository has grown by a few hundred bytes, not by 1 GB.

### 8. Let CI pull the data and check the MD5

Create `.github/workflows/data.yml`:

```yaml
name: data
on:
  push:
    paths: ["data/**.dvc", ".dvc/config", ".github/workflows/data.yml"]
  workflow_dispatch:

jobs:
  pull:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install "dvc[azure]==3.67.1"
      - name: Pull the data from Azure
        env:
          AZURE_STORAGE_CONNECTION_STRING: ${{ secrets.AZURE_STORAGE_CONNECTION_STRING }}
        run: dvc pull
      - name: Same bytes as the pointer
        run: |
          ls -lh data/raw/
          MD5=$(awk '/md5:/{print $3}' data/raw/loans_big.csv.dvc)
          echo "$MD5  data/raw/loans_big.csv" | md5sum -c -
```

The workflow runs only when a pointer, the DVC config or the workflow itself changes, so ordinary code pushes do not download 1 GB.

```bash
git add .github/workflows/data.yml
git commit -m "P3: CI pulls the data and checks the md5"
git push
```

### 9. Watch it fail, then add the secret

In the **Actions** tab, the **data** run turns **red**. Open the failed step **Pull the data from Azure**: it says *Connection string is either blank or malformed*, because the runner has no key yet. `lab check p03` looks for this red run.

Add the key as a secret: on GitHub, open your repository, **Settings**, **Secrets and variables**, **Actions**, **New repository secret**. Name: `AZURE_STORAGE_CONNECTION_STRING`. Secret: your connection string from step 4. Click **Add secret**. DVC reads this variable when `.dvc/config.local` is not there, as on the runner.

Back in **Actions**, open the red run and click **Re-run jobs**, then **Re-run all jobs**. This time the run is **green**, and the last step prints `data/raw/loans_big.csv: OK`: a fresh machine got exactly your bytes.

### 10. Make version 2

The risk team receives new data with lower incomes (drift). Copy the **v2** command from `lab variant` (it adds `--shift`), then:

```bash
dvc add data/raw/loans_big.csv
cat data/raw/loans_big.csv.dvc
dvc push
git add data/raw/loans_big.csv.dvc
git commit -m "P3: dataset version 2 (drift)"
git push
```

The MD5 is new. The pointer changed, so the **data** workflow runs again and turns green.

### 11. Go back in time

Find the commit of version 1 and bring its data back:

```bash
git log --oneline -- data/raw/loans_big.csv.dvc
git checkout <v1-commit> -- data/raw/loans_big.csv.dvc
dvc checkout
md5sum data/raw/loans_big.csv
```

The MD5 is version 1's again. This is the auditors' answer. Return to version 2:

```bash
git checkout HEAD -- data/raw/loans_big.csv.dvc
dvc checkout
lab check p03
```

### 12. Free the space (after your teacher has checked P3)

The disk of your codespace counts against your free GitHub storage: 15 GB-months a month on a free account (20 with the GitHub Student Developer Pack), and a stopped codespace still counts. When it runs out, GitHub refuses to start any codespace until the next month. Your data is safe in Azure, so delete the local copies:

```bash
rm data/raw/loans_big.csv
rm -rf .dvc/cache
du -sh /workspaces
```

`dvc pull` brings the current version back whenever you need it (`lab check p03` passes again after it). Keep only one codespace: delete any other one on github.com/codespaces (**...**, **Delete**), and stop this one at the end of every session.

## Experiment (try and record)

Record each result in your notebook: what you did, what you saw.

1. Run `du -sh .dvc/cache data/raw`. Why is the cache about twice the size of the file?
2. Delete the data and its cached copies (`rm data/raw/loans_big.csv` and `rm -rf .dvc/cache`), then `dvc pull`. How long did it take, and is the MD5 the same?
3. Run `dvc diff HEAD~2` (or with the v1 commit). What does DVC report?
4. Open `.dvc/config` and `.dvc/config.local`. Which one would be dangerous to commit, and why?

## Challenge (optional)

Add a step to `data.yml` that reads the pulled file in chunks with pandas and prints the number of rows and the mean income. Run the workflow on version 1 and on version 2 (the **Run workflow** button uses the latest commit; check out the old pointer in a branch to run it on version 1). How much did the mean income drop? This is the kind of drift a model monitor must detect, which comes later in the course.

## What `lab check p03` checks

| Gate | |
|---|---|
| DVC installed | |
| DVC has a default remote | `dvc remote add -d` |
| The remote points at your Azure storage account | `azure://dvc` and `account_name` |
| No key in Git | the connection string only in `.dvc/config.local` |
| `loans_big.csv` is tracked by DVC, never by Git | a `.dvc` pointer, and the CSV never committed |
| The dataset is yours | rows and seed from `lab variant`, about 1 GB |
| Your file matches its pointer | `dvc status` |
| Every version is in your Azure storage | `dvc push` for both versions |
| Two data versions committed | two different MD5s in the history of the pointer |
| A workflow pulls with the `AZURE_STORAGE_CONNECTION_STRING` secret and checks the MD5 | |
| Everything is committed and pushed | |
| GitHub Actions pulled your current version and the MD5 matched | |
| You saw the data job fail before the key was added | |

## No Azure account?

Use this only if Azure for Students does not accept your sign-up; tell your teacher first. The storage is then a folder inside your codespace, outside your repository. The DVC commands are the same; only the remote changes, and instead of GitHub Actions a **second copy** of your repository pulls the data.

Do steps 1 to 3 as written. Skip step 4. Replace step 5 with:

```bash
mkdir -p /workspaces/dvc-storage
dvc init
dvc remote add -d storage /workspaces/dvc-storage
cat .dvc/config
```

Do steps 6 and 7 as written (in step 7, open `/workspaces/dvc-storage` instead of the portal: `ls /workspaces/dvc-storage/files/md5`). Skip steps 8 and 9. Do step 10 without the workflow, and step 11 as written. Then pull into a second copy, the way a colleague would get your data:

```bash
cd /workspaces
git clone "$(git -C mlops-lab-<roll> remote get-url origin)" p03-second-copy
cd p03-second-copy
dvc pull
md5sum data/raw/loans_big.csv
cd /workspaces/mlops-lab-<roll>
lab check p03
```

The MD5 in the second copy is the same as in your pointer file. `lab check p03` sees the codespace storage and checks the second copy in place of the two GitHub Actions gates. Delete your codespace only after your viva: the storage folder lives inside it. To free space after your viva, delete the second copy and the local data (`rm -rf /workspaces/p03-second-copy data/raw/loans_big.csv .dvc/cache`), but keep `/workspaces/dvc-storage`: it holds your only stored copy.
