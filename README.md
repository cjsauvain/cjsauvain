<!-- Profile README for github.com/cjsauvain — paste into the cjsauvain/cjsauvain repo -->

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1200&color=3B82F6&center=true&vCenter=true&width=650&lines=Hi%2C+I'm+Jordan+%F0%9F%91%8B;AI+%2F+ML+Engineering+student+%40+42+School;From+C+and+systems+to+machine+learning;Looking+for+a+6-month+internship" alt="Typing intro" />

<p>
  <img src="https://img.shields.io/badge/Open%20to-AI%20%7C%20ML%20%7C%20MLOps%20%7C%20Data%20internship-22C55E?style=for-the-badge" alt="Open to internship" />
</p>

<p>
  <a href="https://www.linkedin.com/in/jordan-sauvain-5b0560171/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:cjsauvain@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://jordansauvain.com"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
</p>

</div>

## About me

- 🎓 Student at **42 Angoulême**. I finished the C/systems core curriculum and now build **AI and ML projects in Python.**
- 🧠 I implement models **from scratch** (multilayer perceptron, logistic regression, Q-learning) so I understand what frameworks do under the hood.
- 🤖 Currently learning to build with **LLMs**: I just finished *call-me-maybe* (function calling with constrained decoding). Next up: *RAG Against the Machine* (retrieval-augmented generation) and *Agent Smith*.
- ⚙️ Background in **C and systems programming** from the 42 core curriculum.
- 🎯 Looking for a **6-month end-of-studies internship**: AI Engineer · ML Engineer · MLOps · Data Engineer · Data Scientist.
- 📍 Based in Angoulême, France · looking for an internship **abroad** 🌍

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><img src="assets/titles/call-me-maybe.svg" alt="🧩 call-me-maybe" height="34"/></h3>
      <p align="center"><i>LLM function calling · constrained decoding</i></p>
      <p align="center"><a href="https://github.com/cjsauvain/call-me-maybe"><img src="https://raw.githubusercontent.com/cjsauvain/call-me-maybe/main/assets/call-me-maybe-demo.gif" alt="call-me-maybe demo" height="200"/></a></p>
      Turns natural-language requests into JSON function calls. A finite-state machine built from the schema filters the LLM's logits at every step, so <b>100% of outputs are valid JSON</b>. ~86% test coverage.
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><img src="assets/titles/leaffliction.svg" alt="🌿 Leaffliction" height="34"/></h3>
      <p align="center"><i>Computer vision · CNN in PyTorch · pair project</i></p>
      <p align="center"><a href="https://github.com/C18H24O2/leaffliction"><img src="https://raw.githubusercontent.com/C18H24O2/leaffliction/main/docs/demo.gif" alt="Leaffliction demo" height="200"/></a></p>
      Finds the disease of an apple or grape leaf from a photo. OpenCV and PlantCV separate the leaf from the background and map the diseased areas, then a CNN classifies the leaf. A photo and its augmented copies are never split between training and validation. <b>99.7% accuracy on photos never seen in training.</b>
    </td>
  </tr>
  <tr></tr> <!-- empty row: keeps every visible row odd, so GitHub does not shade it -->
  <tr>
    <td width="50%" align="center"><code>Python</code> <code>Qwen3-0.6B</code> <code>Pydantic</code> <code>pytest</code> <code>mypy</code> <code>uv</code></td>
    <td width="50%" align="center"><code>Python</code> <code>PyTorch</code> <code>OpenCV</code> <code>PlantCV</code> <code>Matplotlib</code> <code>uv</code></td>
  </tr>
  <tr></tr> <!-- empty row: keeps every visible row odd, so GitHub does not shade it -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><img src="assets/titles/multilayer_perceptron.svg" alt="🧠 multilayer_perceptron" height="34"/></h3>
      <p align="center"><i>Neural network from scratch in NumPy</i></p>
      <p align="center"><a href="https://github.com/cjsauvain/multilayer_perceptron"><img src="https://raw.githubusercontent.com/cjsauvain/multilayer_perceptron/main/images/curves.svg" alt="MLP training curves" height="120"/></a></p>
      NumPy-only MLP with backpropagation, mini-batches, early stopping and a full CLI pipeline (split, feature analysis, train, predict) for breast-cancer diagnosis (WDBC). <b>98% accuracy, 97% F1-score.</b>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><img src="assets/titles/IoT.svg" alt="☸️ IoT" height="34"/></h3>
      <p align="center"><i>Kubernetes &amp; GitOps</i></p>
      <p align="center"><a href="https://github.com/cjsauvain/IoT"><img src="https://raw.githubusercontent.com/cjsauvain/IoT/main/assets/inception-of-things-argocd.jpg" alt="Argo CD dashboard" height="120"/></a></p>
      K3s clusters provisioned with Vagrant, plus automatic app deployment through Argo CD and a self-hosted GitLab. This is the infrastructure side of MLOps.
    </td>
  </tr>
  <tr></tr> <!-- empty row: keeps every visible row odd, so GitHub does not shade it -->
  <tr>
    <td width="50%" align="center"><code>Python</code> <code>NumPy</code> <code>pandas</code> <code>Matplotlib</code></td>
    <td width="50%" align="center"><code>K3s</code> <code>k3d</code> <code>Docker</code> <code>Argo CD</code> <code>GitLab</code> <code>Vagrant</code></td>
  </tr>
  <tr></tr> <!-- empty row: keeps every visible row odd, so GitHub does not shade it -->
  <tr>
    <td colspan="2" valign="top">
      <h3 align="center"><img src="assets/titles/Learn2Slither.svg" alt="🐍 Learn2Slither" height="34"/></h3>
      <p align="center"><i>Reinforcement learning agent (Q-learning)</i></p>
      <p align="center"><a href="https://github.com/cjsauvain/Learn2Slither"><img src="https://raw.githubusercontent.com/cjsauvain/Learn2Slither/main/gif/Learn2Slither.gif" alt="Learn2Slither agent playing" height="200"/></a></p>
      A snake that learns to play with Q-learning, using only a 4-direction view from its head. Trained models can be exported and reloaded. <b>Best snake length: 58 on a 10×10 board.</b>
    </td>
  </tr>
  <tr></tr> <!-- empty row: keeps every visible row odd, so GitHub does not shade it -->
  <tr>
    <td colspan="2" align="center"><code>Python</code> <code>Q-learning</code> <code>pygame</code> <code>uv</code></td>
  </tr>
</table>

### 📊 More machine learning

- **[dslr:](https://github.com/cjsauvain/dslr)** one-vs-all logistic regression from scratch to sort Hogwarts students, ~0.97 accuracy
- **[ft_linear_regression:](https://github.com/cjsauvain/ft_linear_regression)** linear regression with gradient descent, evaluated with R²

### ⚙️ Systems programming

- **[ft_malloc:](https://github.com/cjsauvain/ft_malloc)** custom `malloc`, `free` and `realloc` in C
- **[woody_woodpacker:](https://github.com/cjsauvain/woody_woodpacker)** ELF64 packer in C and x86-64 assembly, with AES encryption
- **[ft_irc:](https://github.com/cjsauvain/ft_irc)** IRC server in C++, compatible with an official client

## Tech stack

**ML and data**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white" alt="uv" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
<img src="https://img.shields.io/badge/PlantCV-2E7D32?style=flat-square" alt="PlantCV" />
<img src="https://img.shields.io/badge/CNNs-6B7280?style=flat-square" alt="Convolutional neural networks" />
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib" />
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />

**DevOps and infrastructure**
<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />

**Systems programming**
<br/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />

## Activity

<div align="center">

<img src="https://streak-stats.demolab.com/?user=cjsauvain&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cjsauvain/cjsauvain/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cjsauvain/cjsauvain/output/github-snake.svg" />
  <img alt="Contribution graph snake" src="https://raw.githubusercontent.com/cjsauvain/cjsauvain/output/github-snake.svg" />
</picture>

</div>
