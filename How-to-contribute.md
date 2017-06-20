## Introduction ##
This is a guide for contributions to Toro source code. The aim of this guide is to improve submission acceptance by ensuring that the contribution follows a set of rules. We present first the way to submit a contribution and then the code style. Both mechanism must be respect to approve the submission.    

## Report a Bug ##

## Submissions ##
### Submission by email ###
* Submit the unit/file you modified by mail as attachment,
* Subject of the mail may contain the ticket number if it is a bug fix,
* Body of the mail MUST explicitly approve that the attachment submitted does not contain any copyrighted content, no code coming from other open source project, the submitter MUST agree to have modified content by its own without copying from external resource,
* Body of the mail MUST contain the standard ISC license granting all rights of the modifications supplied to the project owner ie: Toro Kernel,
* Your submission (as a unit/file) MUST contain only a single patch/modification,
* Your submission MUST NOT contain multiple patches/modifications, otherwise your submission will be rejected,
* Your submission MUST BE based from the latest version of the source tree,
* Tests need to compile properly otherwise your submission will be rejected,

### Submission by pull request ###
* Submit a pull request from development branch which it has been forked from master,
* Your submission may be split in several commits, 
* Commit(s) title(s) may contain the ticket number if it is a bug fix,
* Commit body MUST describe the aim of the commit, in other words, write a meaningful commit message,
* Tests need to compile properly otherwise your submission will be rejected, this is automated by relying on travis. You can check the status of the building of any branch.  

### General tips ###
* Your submission will be reviewed and committed by one of the maintainers,
* The whole project needs to pass coverage and no new regression should appear, otherwise your submission will be rejected,
* This methodology offers you the expertise of core developers adapting your submission to be compliant with proper guidelines moreover this methodology provides you with the fastest way to get the most up-to-date whole source tree including your modification your patch, once merged, will be maintained as prime source by the core developers of TORO kernel.

## Toro Code Syntax Style ##

https://edn.embarcadero.com/article/10280

http://kodu.ut.ee/~jellen/delphi/cs.html
