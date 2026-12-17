<a href="https://www.linkedin.com/in/maryam-hajishah/"><img alt="Maryam Hajishah, AI Engineer / Platform Engineer, taking AI to production." src="assets/banner.svg" width="100%"></a>

<p>
  <a href="https://www.linkedin.com/in/maryam-hajishah/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Maryam%20Hajishah-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://maryamhajishah.github.io"><img alt="Website: maryamhajishah.github.io" src="https://img.shields.io/badge/Website-maryamhajishah%2Egithub%2Eio-0E1B33?style=for-the-badge&cacheSeconds=86400"></a>
  <img alt="Open to platform and AI-platform roles" src="https://img.shields.io/badge/Open%20to-platform%20%26%20AI--platform%20roles-2E7D5B?style=for-the-badge">
</p>

## Recent work

<table>
<tr>
<td width="50%" valign="top">

**[mlops-credit-risk](https://github.com/MaryamHajishah/mlops-credit-risk)**<br>
A credit-risk model that only ships if it makes cheaper decisions than the one in service. Taking the threshold from the cost matrix brings the cost per applicant to 0.575, against 0.755 at the usual 0.50 cut-off. Three gates keep a weak model out of the registry, a challenger needs 0.90 bootstrap confidence to replace the champion, and the API swaps champions without a restart.<br>
<img src="https://img.shields.io/badge/Python-18181B?style=flat-square"> <img src="https://img.shields.io/badge/MLflow-18181B?style=flat-square"> <img src="https://img.shields.io/badge/FastAPI-18181B?style=flat-square"> <img src="https://img.shields.io/badge/Docker-18181B?style=flat-square"> <img src="https://img.shields.io/badge/Kubernetes-18181B?style=flat-square">

</td>
<td width="50%" valign="top">

**[rag-vector-search](https://github.com/MaryamHajishah/rag-vector-search)**<br>
Question answering over the EU AI Act, GDPR and the Medical Device Regulation: every answer cites the passages it used, or the system refuses. The same chunks are indexed in pgvector (exact, HNSW, IVFFlat) and Qdrant, and vector, hybrid and reranked retrieval are measured by recall@5, MRR and latency on a laptop CPU. Chunking by legal unit lifts recall@5 from 0.464 to 0.646, and a CI gate guards it.<br>
<img src="https://img.shields.io/badge/Python-18181B?style=flat-square"> <img src="https://img.shields.io/badge/pgvector-18181B?style=flat-square"> <img src="https://img.shields.io/badge/Qdrant-18181B?style=flat-square"> <img src="https://img.shields.io/badge/FastAPI-18181B?style=flat-square"> <img src="https://img.shields.io/badge/Docker-18181B?style=flat-square">

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[HPC-benchmark](https://github.com/MaryamHajishah/HPC-benchmark)**<br>
Dense matrix multiplication in C, OpenMP, MPI and CUDA on an i9-12900K and a Tesla T4, all measured against one sequential baseline: 7.8× on 8 OpenMP threads, 5.2× with MPI, 4.3 TFLOP/s with cuBLAS in single precision. In double precision the whole T4 only matches 8 CPU cores, and a 2× MPI slowdown is traced to how the compiler treats one loop.<br>
<img src="https://img.shields.io/badge/C-18181B?style=flat-square"> <img src="https://img.shields.io/badge/OpenMP-18181B?style=flat-square"> <img src="https://img.shields.io/badge/MPI-18181B?style=flat-square"> <img src="https://img.shields.io/badge/CUDA-18181B?style=flat-square"> <img src="https://img.shields.io/badge/Intel%20Advisor-18181B?style=flat-square">

</td>
<td width="50%" valign="top">

**[The Quiet Victory](https://maryamhajishah.github.io/d3-disaster-mortality-trends/)** · [code](https://github.com/MaryamHajishah/d3-disaster-mortality-trends)<br>
A scrollytelling site on a century of natural disasters, built with D3.js on EM-DAT data. Recorded disasters grew about 46× since the 1900s, yet the odds of dying in one fell 93%. Six scroll steps, one chart each, ending on a country map with a decade toggle.<br>
<img src="https://img.shields.io/badge/D3.js-18181B?style=flat-square"> <img src="https://img.shields.io/badge/EM--DAT-18181B?style=flat-square"> <img src="https://img.shields.io/badge/scrollytelling-18181B?style=flat-square"> <img src="https://img.shields.io/badge/live-2E7D5B?style=flat-square">

</td>

</tr>
</table>

## Stack

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=gcp,kubernetes,terraform,docker,githubactions,linux,bash,nginx,ansible,prometheus,grafana,py,go,c,postgres,mysql,fastapi,sklearn,d3,git&perline=10" alt="Google Cloud, Kubernetes, Terraform, Docker, GitHub Actions, Linux, Bash, NGINX, Ansible, Prometheus, Grafana, Python, Go, C, PostgreSQL, MySQL, FastAPI, scikit-learn, D3, Git"></a>

Plus Argo CD, Istio, Helm, Keycloak, MAAS, OpenStack, ActiveMQ, MLflow, pgvector and Qdrant, and CUDA, OpenMP and MPI.

<sub>Publication: contributing author, <i>Unsupervised Algorithms: Clustering</i> (book, 2023, ISBN 978-622-317-100-0).</sub>
