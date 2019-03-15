# What is Reader
Reader is a product developed for attorneys and judges at the Board of Veteran Appeals. Attorneys and judges need to review 100's or sometimes 1000's of documents for every decision they right. Reader provides a fast and powerful interface for reviewing these documents. 

# How to access Reader
Users need to have the "Reader" CSS role to access Reader. In our development mode all users have the "Reader" role, but `BVASCASPER1` is the best user to test Reader with since they have several appeals to review. To open Reader go to the [switch users page](Caseflow-Demo-users#changing-users). Then proceed to the user's Queue. Either by going to `/queue` or clicking on the Queue link on the switch users page.

[[images/NavigateToQueue.png]]

From the user's Queue you can navigate to Reader for any of the cases assigned to them. These cases have different numbers and different types of documents to make it easy to test different scenarios.

[[images/ViewDocuments.png]]

# Screens
Reader has two main screens.

## Document List
[[images/ReaderDocumentList.png]]

The document list is the page users will land on first. It's a directory of all the available documents. The image above is numbered to point out some of the major features:

1. This accordion expands to show the user some basic information about the appeal such as the docket number, and what issues are on appeal. This feature may now be obviated by Queue's Case Details page.
2. Reader provides metadata search to allow users to quickly find the document they're looking for. Users can search by date, document type, comments, issue tags, or category.
3. The table allows users to both filter and sort by various columns to make case review as efficient as possible.
4. Each row in the table shows metadata of the document, as well as a link to the document viewer. The link is bolded, until clicked on. Once a user has viewed a document it becomes unbolded (like a G-Mail inbox). The most recently viewed document is denoted by a small triangle.
