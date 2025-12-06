Assignment 2: Linux File System Operations, Permissions, and Forensic Analysis
Project Overview

This repository contains comprehensive solutions to all the tasks outlined in Assignment 2, which focuses on Linux file system operations, user permissions, and forensic analysis. The work demonstrates a high level of proficiency in command-line navigation, automation, and security auditing within a Linux environment.

📁 Repository Structure

assignment_commands.sh: A shell script containing all the commands used to solve each question. Commands are modular, allowing selective execution for each task.

README.md: This documentation file summarizes the assignment objectives, methodology, and outcomes.

screenshots/: A directory containing visual evidence of command execution (Q1.png through Q17.png), showing the outputs of each task.

forensics/, log_analysis/, compress_test/, etc.: Sample directories created during task execution to simulate real-world scenarios for forensic analysis, log auditing, and file compression tests.

🎯 Purpose of the Assignment

The primary objectives of this assignment were to:

Validate competence in navigating and manipulating the Linux file system.

Apply advanced Linux techniques, including brace expansion, wildcard usage, and find command logic.

Explore various compression strategies and backup rotation methods.

Audit user and group permissions, with a focus on sudo configurations.

Simulate forensic environments to analyze compromised system scenarios.

📖 Key Learnings
🔍 Technical Insights

Compression Algorithms: Gained practical understanding of the trade-offs between different compression methods (gzip, bzip2, xz) in terms of speed and compression ratio.

File Discovery: Learned to effectively combine multiple search criteria using the find command to locate files with potential security risks, such as world-writable files or files with unusual ownership.

Line Endings: Identified compatibility issues between Linux (LF) and Windows (CRLF) line endings, understanding their impact on script execution and log file analysis.

Incremental Backups: Applied rsync --link-dest for efficient backup rotation, reducing storage overhead while ensuring data integrity across backup cycles.

Access Control: Explored how sudo privileges and group memberships influence system access and security. Specifically, the assignment examined how misconfigured permissions could lead to potential vulnerabilities.

⚡ Challenges and Recommendations
🧩 Challenges Encountered

Certain tasks (e.g., creating device files, changing ownership) required elevated privileges, necessitating the use of sudo. Detailed instructions for sudo usage are provided in the script.

Managing large datasets over SSH highlighted the need for bandwidth-efficient tools such as less and tac to avoid data overload.

Ensuring that brace expansions generated precise and non-redundant file structures without causing unnecessary file duplication required careful attention to syntax.

✅ Recommendations

Security Auditing: Use tools like ls -l, stat, and find to examine file permissions and detect anomalies, such as SUID/SGID bits or world-writable files, which could pose security risks.

Backup Strategy: For production environments, consider using deduplication tools like borg or restic rather than ad-hoc methods like tar and gzip to improve backup efficiency and reliability.

Log Management: To streamline remote log analysis, prefer streaming tools such as less, grep, and awk to minimize the amount of data transferred over SSH, enhancing performance.

Privilege Management: Ensure the principle of least privilege is applied by regularly auditing /etc/sudoers and group memberships. This helps limit unnecessary access to sensitive system functions.

🔁 Reproducibility Instructions

To reproduce the assignment environment and validate the solutions, follow these steps:

Clone the Repository:

git clone https://github.com/eliekayitare/Introduction_to_linux.git
cd Introduction_to_linux
git checkout 27001_abera_brenda_assignment2


Review and Execute Commands:

Open assignment_commands.sh and review the commands used to solve each question.

Execute the relevant sections based on your needs.

Verify Outputs:

After running the commands, refer to the screenshots in the screenshots/ directory for visual confirmation of the results. Each screenshot corresponds to a specific question (e.g., Q1.png, Q2.png, etc.).

📊 Conclusion

This assignment allowed me to develop a deeper understanding of Linux file system operations, including complex tasks such as file permission auditing, backup strategies, and forensic analysis. I gained valuable experience using a variety of Linux tools and commands to solve real-world problems, all while adhering to best practices for system security and automation.
