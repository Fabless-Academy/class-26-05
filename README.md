# class-26-05
fabless internship 5th class

팹리스 점프업 일경험 프로그램 4기

## [Schedule](./schedule.md)

## [수업자료](https://github.com/Fabless-Academy/Fabless-internship-materials)

## Daily issue dispatch

The daily dispatch workflow creates issues in non-archived organization repositories
with the `tc-project` topic. Configure the `DAILY_ISSUE_TOKEN` Actions secret with a
fine-grained personal access token owned by an account that can create issues in
every target repository. Select the organization as the resource owner, grant access
to all target repositories (including newly added ones), and grant **Issues: Read and
write** and **Metadata: Read** permissions. Obtain organization approval and SSO
authorization if required. The default `GITHUB_TOKEN` cannot grant access to other
repositories.

If dispatch fails with `Resource not accessible by personal access token`, check the
token's repository selection, permissions, organization approval, and the account's
access to the named repository, then update the secret as needed. The workflow
continues with the remaining repositories but fails the job if any issue lookup or creation
fails. A rerun checks each target for an existing issue with the exact daily title
for the current Korea Standard Time date, including closed issues, and skips
creation when it finds one.

## [google sheet](https://docs.google.com/spreadsheets/d/1wHAPaFE64uvyExWjRZ0yT1cLiGK9Vg58zMKKs73vggk/edit?usp=sharing)

## G-drive
  - [자료](https://drive.google.com/drive/folders/1Y6-spiJtTGPVkLdT_SwrAzncAYPEjSfL)
  - [공유](https://drive.google.com/drive/folders/13kUSx-5OdCEnjqdNXYjy8MMDRazOEgLq)

---

## Classmates

1. [강민석](https://github.com/Fabless-Academy/FI-05-01_KMS)
2. \- <!-- 2. [김민석](https://github.com/Fabless-Academy/FI-05-02_KMS) -->
3. \-
4. [김준우](https://github.com/Fabless-Academy/kimj)
5. [김진원](https://github.com/Fabless-Academy/FI-05-05_KJW)
6. [배한성](https://github.com/Fabless-Academy/FI-05-06_BHS)
7. [성원제](https://github.com/Fabless-Academy/FI-05-07_SWJ)
8. [이동근](https://github.com/Fabless-Academy/FI-05-08_LDG)
9. \-<!-- 9. [이상협](https://github.com/Fabless-Academy/FI-05-09_LSH) -->
10. \-
11. [이영민](https://github.com/Fabless-Academy/FI-05-11_LYM)
12. [이영현](https://github.com/Fabless-Academy/FI-05-12_LYH)
13. [이주형](https://github.com/Fabless-Academy/FI-05-13_LJH)
14. [정광근](https://github.com/Fabless-Academy/FI-05-14_JGG)
15. [조민희](https://github.com/Fabless-Academy/FI-05-15_CMH)
16. [최기훈](https://github.com/Fabless-Academy/FI-05-16_CGH)
17. [홍다훈](https://github.com/Fabless-Academy/FI-05-17_HDH)
