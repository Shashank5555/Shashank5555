<img src="./assets/hero.svg" alt="Sai Shashank Yerra — Integration Engineer, banking payments, APIs and data platforms" width="100%" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&pause=1200&color=22D3EE&center=true&vCenter=true&width=760&height=40&lines=Payments+move+because+someone+builds+the+pipes.;Python+%7C+FastAPI+%7C+PySpark+%7C+SQL+%7C+Kubernetes;ACH%2FNACHA+%7C+ISO+20022+%7C+X12+820+%7C+OAuth+2.0" alt="Payments move because someone builds the pipes. Python, FastAPI, PySpark, SQL, Kubernetes. ACH/NACHA, ISO 20022, X12 820, OAuth 2.0." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sai-shashank-yerra"><img src="https://img.shields.io/badge/LinkedIn-0B1220?style=flat-square&logo=linkedin&logoColor=22D3EE" alt="LinkedIn" /></a>
  &nbsp;
  <a href="mailto:YOUR_EMAIL_HERE"><img src="https://img.shields.io/badge/Email-0B1220?style=flat-square&logo=maildotru&logoColor=22D3EE" alt="Email" /></a>
  &nbsp;
  <a href="#featured-work"><img src="https://img.shields.io/badge/Featured_Work-0B1220?style=flat-square&logo=github&logoColor=22D3EE" alt="Featured work" /></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Alpharetta,_GA-0B1220?style=flat-square&logo=googlemaps&logoColor=22D3EE" alt="Based in Alpharetta, Georgia" />
</p>

<img src="./assets/divider.svg" alt="" width="100%" />

## About

I build and operate the integration layer that banks and enterprises depend on — the systems that take a payment file in one format, validate it, transform it, and land it correctly on the other side.

Day to day that means Python and SQL against production payment flows: REST APIs, IBM Sterling B2B business processes, ACH/NACHA and ISO 20022 output generation, and transaction-level reconciliation across source files, intermediate outputs, database records, and API responses. Before payments I built FastAPI backends and PySpark ingestion pipelines, and I still ship the infrastructure they run on — Docker, Kubernetes, Terraform, Jenkins.

The through-line is data correctness under pressure. When a batch of payments doesn't balance, someone has to trace it from the inbound file through five systems to the control total that disagrees. That's the work I'm good at.

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Currently</b><br/>
      <sub>Integration Engineer at LVT Labs, on a banking payables platform — payment APIs, Sterling B2B flows, ACH/NACHA generation, OAuth/OIDC-secured access.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Reaching for</b><br/>
      <sub>Python, data engineering, and backend roles where correctness and scale both matter. Open to opportunities.</sub>
    </td>
    <td width="33%" valign="top">
      <b>Sharpening</b><br/>
      <sub>Distributed data processing, event-driven architecture, and applied ML — carried over from graduate work in deep learning and LLMs.</sub>
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" alt="" width="100%" />

## Featured Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Shashank5555/virtual-eye">Virtual Eye</a></h4>
      <sub><b>Image captioning for the visually impaired.</b> CNN encoder paired with a recurrent decoder in PyTorch, trained on Flickr30k to generate natural-language descriptions of a scene. Covers the full loop: dataset ingestion, vocabulary construction, transfer learning from pretrained torchvision backbones, and caption evaluation.</sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/PyTorch-0B1220?style=flat-square&logo=pytorch&logoColor=22D3EE" alt="PyTorch" />
      <img src="https://img.shields.io/badge/Computer_Vision-0B1220?style=flat-square" alt="Computer Vision" />
      <img src="https://img.shields.io/badge/Deep_Learning-0B1220?style=flat-square" alt="Deep Learning" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Shashank5555/llm-book-recommender">LLM Book Recommender</a></h4>
      <sub><b>Retrieval-driven recommendations over 10k scraped titles.</b> LLM-powered extraction pulls structured records — title, author, genre, synopsis, ratings — from unstructured listing pages, then LangChain and a vector store surface semantically similar books from a free-text description rather than keyword overlap.</sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/LangChain-0B1220?style=flat-square&logo=langchain&logoColor=22D3EE" alt="LangChain" />
      <img src="https://img.shields.io/badge/OpenAI-0B1220?style=flat-square&logo=openai&logoColor=22D3EE" alt="OpenAI" />
      <img src="https://img.shields.io/badge/Vector_Search-0B1220?style=flat-square" alt="Vector Search" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Shashank5555/market-sentiment-portfolio">Market Sentiment &amp; Portfolio Optimization</a></h4>
      <sub><b>Does sentiment actually move price?</b> Scores a corpus of market-moving tweets, aligns the sentiment series against Tesla and Bitcoin price history, tests the correlation, and feeds the result into a two-asset portfolio optimization. An honest look at signal versus noise, not a backtest that only reports the wins.</sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/Pandas-0B1220?style=flat-square&logo=pandas&logoColor=22D3EE" alt="Pandas" />
      <img src="https://img.shields.io/badge/NLTK-0B1220?style=flat-square" alt="NLTK" />
      <img src="https://img.shields.io/badge/Quant_Analysis-0B1220?style=flat-square" alt="Quantitative Analysis" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Shashank5555/tweet-sentiment-benchmark">Transformer vs. Baseline Sentiment</a></h4>
      <sub><b>What does a transformer buy you over Naive Bayes?</b> Benchmarks a fine-tuned BERTweet pipeline against a classical bag-of-words classifier on 50k labelled tweets, measured on accuracy, precision, recall and inference cost — so the tradeoff is stated in numbers instead of assumed.</sub>
      <br/><br/>
      <img src="https://img.shields.io/badge/Transformers-0B1220?style=flat-square&logo=huggingface&logoColor=22D3EE" alt="Hugging Face Transformers" />
      <img src="https://img.shields.io/badge/scikit--learn-0B1220?style=flat-square&logo=scikitlearn&logoColor=22D3EE" alt="scikit-learn" />
      <img src="https://img.shields.io/badge/NLP-0B1220?style=flat-square" alt="Natural Language Processing" />
    </td>
  </tr>
</table>

<sub>Also on the shelf: a <a href="https://github.com/Shashank5555/video-feed-diff">frame-differencing tool</a> that detects visual change between a reference image and a video feed using SSIM and contour analysis in OpenCV, and a <a href="https://github.com/Shashank5555/spark-big-data-platform">PySpark platform project</a> on Databricks covering distributed ingestion and Spark SQL transformation at scale.</sub>

<img src="./assets/divider.svg" alt="" width="100%" />

## Toolkit

<table>
  <tr>
    <td valign="top"><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0B1220?style=flat-square&logo=python&logoColor=22D3EE" alt="Python" />
      <img src="https://img.shields.io/badge/SQL-0B1220?style=flat-square&logo=postgresql&logoColor=22D3EE" alt="SQL" />
      <img src="https://img.shields.io/badge/Java-0B1220?style=flat-square&logo=openjdk&logoColor=22D3EE" alt="Java" />
      <img src="https://img.shields.io/badge/Bash-0B1220?style=flat-square&logo=gnubash&logoColor=22D3EE" alt="Bash" />
      <img src="https://img.shields.io/badge/Jython-0B1220?style=flat-square" alt="Jython" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Backend &amp; APIs</b></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-0B1220?style=flat-square&logo=fastapi&logoColor=22D3EE" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Pydantic-0B1220?style=flat-square&logo=pydantic&logoColor=22D3EE" alt="Pydantic" />
      <img src="https://img.shields.io/badge/REST-0B1220?style=flat-square" alt="REST APIs" />
      <img src="https://img.shields.io/badge/Postman-0B1220?style=flat-square&logo=postman&logoColor=22D3EE" alt="Postman" />
      <img src="https://img.shields.io/badge/Nginx-0B1220?style=flat-square&logo=nginx&logoColor=22D3EE" alt="Nginx" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/PySpark-0B1220?style=flat-square&logo=apachespark&logoColor=22D3EE" alt="PySpark" />
      <img src="https://img.shields.io/badge/Databricks-0B1220?style=flat-square&logo=databricks&logoColor=22D3EE" alt="Databricks" />
      <img src="https://img.shields.io/badge/Pandas-0B1220?style=flat-square&logo=pandas&logoColor=22D3EE" alt="Pandas" />
      <img src="https://img.shields.io/badge/NumPy-0B1220?style=flat-square&logo=numpy&logoColor=22D3EE" alt="NumPy" />
      <img src="https://img.shields.io/badge/Spark_SQL-0B1220?style=flat-square" alt="Spark SQL" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Cloud &amp; DevOps</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-0B1220?style=flat-square&logo=docker&logoColor=22D3EE" alt="Docker" />
      <img src="https://img.shields.io/badge/Kubernetes-0B1220?style=flat-square&logo=kubernetes&logoColor=22D3EE" alt="Kubernetes" />
      <img src="https://img.shields.io/badge/Terraform-0B1220?style=flat-square&logo=terraform&logoColor=22D3EE" alt="Terraform" />
      <img src="https://img.shields.io/badge/Ansible-0B1220?style=flat-square&logo=ansible&logoColor=22D3EE" alt="Ansible" />
      <img src="https://img.shields.io/badge/Jenkins-0B1220?style=flat-square&logo=jenkins&logoColor=22D3EE" alt="Jenkins" />
      <img src="https://img.shields.io/badge/GitLab_CI-0B1220?style=flat-square&logo=gitlab&logoColor=22D3EE" alt="GitLab CI" />
      <img src="https://img.shields.io/badge/Azure_DevOps-0B1220?style=flat-square&logo=azuredevops&logoColor=22D3EE" alt="Azure DevOps" />
      <img src="https://img.shields.io/badge/Grafana-0B1220?style=flat-square&logo=grafana&logoColor=22D3EE" alt="Grafana" />
      <img src="https://img.shields.io/badge/DigitalOcean-0B1220?style=flat-square&logo=digitalocean&logoColor=22D3EE" alt="DigitalOcean" />
      <img src="https://img.shields.io/badge/VMware_ESXi-0B1220?style=flat-square&logo=vmware&logoColor=22D3EE" alt="VMware vSphere and ESXi" />
      <img src="https://img.shields.io/badge/Git-0B1220?style=flat-square&logo=git&logoColor=22D3EE" alt="Git" />
      <img src="https://img.shields.io/badge/Linux-0B1220?style=flat-square&logo=linux&logoColor=22D3EE" alt="Linux" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Payment Systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/ACH%2FNACHA-0B1220?style=flat-square" alt="ACH and NACHA" />
      <img src="https://img.shields.io/badge/ISO_20022-0B1220?style=flat-square" alt="ISO 20022" />
      <img src="https://img.shields.io/badge/pain_%C2%B7_pacs_%C2%B7_camt-0B1220?style=flat-square" alt="ISO 20022 pain, pacs and camt message families" />
      <img src="https://img.shields.io/badge/X12_820_%C2%B7_824_%C2%B7_997-0B1220?style=flat-square" alt="X12 820, 824 and 997" />
      <img src="https://img.shields.io/badge/Remittance_Processing-0B1220?style=flat-square" alt="Remittance processing" />
      <img src="https://img.shields.io/badge/Reconciliation-0B1220?style=flat-square" alt="Reconciliation and control totals" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Enterprise Integration</b></td>
    <td>
      <img src="https://img.shields.io/badge/IBM_Sterling_B2B-0B1220?style=flat-square&logo=ibm&logoColor=22D3EE" alt="IBM Sterling B2B Integrator" />
      <img src="https://img.shields.io/badge/Sterling_File_Gateway-0B1220?style=flat-square&logo=ibm&logoColor=22D3EE" alt="IBM Sterling File Gateway" />
      <img src="https://img.shields.io/badge/Sterling_Secure_Proxy-0B1220?style=flat-square&logo=ibm&logoColor=22D3EE" alt="IBM Sterling Secure Proxy" />
      <img src="https://img.shields.io/badge/IBM_MQ-0B1220?style=flat-square&logo=ibm&logoColor=22D3EE" alt="IBM MQ" />
      <img src="https://img.shields.io/badge/BPML-0B1220?style=flat-square" alt="BPML business process modelling language" />
      <img src="https://img.shields.io/badge/Extended_Rules-0B1220?style=flat-square" alt="Sterling maps and Extended Rules" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Secure Transfer</b></td>
    <td>
      <img src="https://img.shields.io/badge/SFTP-0B1220?style=flat-square" alt="SFTP" />
      <img src="https://img.shields.io/badge/AS2-0B1220?style=flat-square" alt="AS2" />
      <img src="https://img.shields.io/badge/HTTPS-0B1220?style=flat-square" alt="HTTPS" />
      <img src="https://img.shields.io/badge/Managed_File_Transfer-0B1220?style=flat-square" alt="Managed File Transfer" />
      <img src="https://img.shields.io/badge/DMZ_%C2%B7_Load_Balancing-0B1220?style=flat-square" alt="DMZ architecture and load balancing" />
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Identity &amp; Access</b></td>
    <td>
      <img src="https://img.shields.io/badge/OAuth_2.0-0B1220?style=flat-square&logo=auth0&logoColor=22D3EE" alt="OAuth 2.0" />
      <img src="https://img.shields.io/badge/OpenID_Connect-0B1220?style=flat-square&logo=openid&logoColor=22D3EE" alt="OpenID Connect" />
      <img src="https://img.shields.io/badge/SAML_2.0-0B1220?style=flat-square" alt="SAML 2.0" />
      <img src="https://img.shields.io/badge/Microsoft_Entra_ID-0B1220?style=flat-square&logo=microsoftazure&logoColor=22D3EE" alt="Microsoft Entra ID" />
      <img src="https://img.shields.io/badge/JWT-0B1220?style=flat-square&logo=jsonwebtokens&logoColor=22D3EE" alt="JSON Web Tokens" />
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" alt="" width="100%" />

## Education

**Master of Professional Studies, Data Science** — University of Maryland, Baltimore County · May 2024 · CGPA 3.9 / 4.0

<sub>Graduate coursework in deep learning, large language models, distributed data processing on Databricks, and applied statistics — where most of the featured work above started.</sub>

<img src="./assets/divider.svg" alt="" width="100%" />

## Certifications

<img src="https://img.shields.io/badge/IBM_MQ_Developer_Essentials-0B1220?style=flat-square&logo=ibm&logoColor=22D3EE" alt="IBM MQ Developer Essentials" />
<img src="https://img.shields.io/badge/Red_Hat_Enterprise_Linux_Fundamentals-0B1220?style=flat-square&logo=redhat&logoColor=22D3EE" alt="Fundamentals of Red Hat Enterprise Linux" />
<img src="https://img.shields.io/badge/Applied_ML_in_Python_%C2%B7_U_Michigan-0B1220?style=flat-square&logo=coursera&logoColor=22D3EE" alt="Applied Machine Learning in Python, University of Michigan" />

<img src="./assets/divider.svg" alt="" width="100%" />

## Get in touch

I'm open to Python, data engineering, and backend engineering roles. The fastest way to reach me is LinkedIn.

<p>
  <a href="https://www.linkedin.com/in/sai-shashank-yerra"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0B1220?style=for-the-badge&logo=linkedin&logoColor=22D3EE" alt="Connect on LinkedIn" /></a>
  &nbsp;
  <a href="mailto:YOUR_EMAIL_HERE"><img src="https://img.shields.io/badge/Send_an_Email-0B1220?style=for-the-badge&logo=maildotru&logoColor=22D3EE" alt="Send an email" /></a>
</p>

<sub>Alpharetta, GA</sub>
