# odhyp.com

a minimal, personal website.

<br>

<samp>code is licensed under <a href='./LICENSE'>MIT</a>,<br> words and images are licensed under <a href='https://creativecommons.org/licenses/by-nc-sa/4.0/'>CC BY-NC-SA 4.0</a></samp>.

<br>

<details>
<summary><samp>note to self</samp></summary>

## Local dev on a new machine

Content lives in the Obsidian vault repo, linked into this repo as `orion/`.

1. Clone both repos side by side:

   ```bash
   git clone https://github.com/odhyp/odhyp.com.git
   git clone https://github.com/odhyp/orion.git
   ```

2. Link the vault in (Git Bash, from `odhyp.com/`):

   ```bash
   cmd //c 'mklink /J orion ..\orion'
   ```

3. Install tools and run:

   ```bash
   mise install
   mise run dev
   ```

To remove the link, use `cmd //c 'rmdir orion'`. Never `rm -rf orion`: it can delete the vault.

On macOS or Linux, use `ln -s ../orion orion` instead of step 2.

</details>
