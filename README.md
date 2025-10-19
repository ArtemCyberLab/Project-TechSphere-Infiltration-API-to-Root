Project Goal

My goal was to perform a complete process of reconnaissance and exploitation of a vulnerable lab machine: from service discovery to privilege escalation and artifact collection, using network and web reconnaissance tools, as well as command injection and Docker privilege escalation techniques.

Project Description (What I Did)

I executed the following steps sequentially:

Network and service reconnaissance: used nmap to identify open ports and service versions, saving results for further analysis.

Web reconnaissance: utilized gobuster and curl to find hidden directories and pages, analyzed robots.txt and the sitemap, and saved relevant pages for further exploration.

Functionality testing: discovered a /ping endpoint, tested it for command injection using URL-encoded newline, obtained system command output (ls, cat) to inspect the server’s file structure.

Gaining access: leveraged discovered credentials to log in via SSH, checked user groups and permissions.

Privilege escalation: identified that the user belonged to the docker group, exploited this by running a container with mounted filesystem to gain a root shell.

Artifact collection: organized the results from scans, exploits, and command outputs, saving all data for reporting and analysis.

Conclusion

I successfully reproduced the full exploitation workflow of the lab machine: from initial reconnaissance to root access. Throughout the project, I reinforced my skills in network and web reconnaissance, command output analysis, injection testing, and privilege escalation via Docker. The results highlighted the critical importance of proper user input handling and restricting user privileges when working with containers.
