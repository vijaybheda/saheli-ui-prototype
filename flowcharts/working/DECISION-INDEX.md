# DECISION-INDEX (P2)
28:The platform must support the complete business lifecycle, starting from user registration and vendor approval to product listing, customer requests, quotations, order placement, payments, production/service fulfillment, delivery, order closure, ratings, reviews, and archived conversations.
35:- A seller can register and request approval to provide one or more services.
40:- Some products require customization and service-provider approval.
41:- Some orders require quotation-based approval before payment.
46:- Admins will have centralized control over vendors, approvals, users, orders, services, configurations, and platform operations.
60:- Approve or reject vendor registration requests.
62:- Approve or reject individual service categories requested by a vendor.
92:The exact permissions of the Project Head should be configurable by the Admin.
107:The permissions and responsibilities of this role should be configurable.
124:- Request quotations.
137:Certain buyer/customer activities may require approval depending on the applicable business rules or service workflow.
160:- Receive admin approval or rejection.
166:- Accept or reject customization requests.
167:- Submit quotations.
243:- No customization approval is required when the product is purchased as-is.
280:## 4.4 Customization and Approval Flow
290:9. Seller either accepts or rejects the request.
292:If rejected:
298:If accepted:
306:When a buyer opens a product, the product detail screen must display:
369:| 100+ pieces   | Configurable bulk price  |
416:11. Seller accepts or rejects the request.
417:12. If accepted, the order proceeds to payment and fulfillment.
418:13. If rejected, the buyer is notified and the order cannot proceed.
545:The exact category structure must be configurable by the Admin and/or authorized service providers.
572:If multiple professionals are needed or the selected services cannot fit within the available time, the system should handle that situation according to the booking rules rather than confirming an invalid appointment.
625:Its workflow will be similar to a quotation-based customized service rather than a simple direct purchase.
640:## 8.3 Seller Review and Approval
650:If accepted:
652:- Seller accepts the request.
654:- Seller can provide the applicable price/quotation.
655:- Buyer can review the quotation.
659:If rejected:
661:- Buyer receives a rejection notification.
663:- The request is closed or handled according to the configured rejection workflow.
689:Bulk orders will follow a quotation/request-based process.
733:11. Seller accepts or rejects the request.
735:If accepted:
740:If rejected:
742:- The buyer receives a rejection notification.
751:Painting Work will primarily operate through a customized requirement and quotation-based workflow.
790:## 10.4 Seller Review and Quotation
796:5. Seller accepts or rejects the request.
798:If the seller can fulfill the request:
800:- Seller accepts the request.
801:- Seller prepares a quotation.
803:- Buyer receives the quotation.
804:- Buyer can review the quotation.
806:- After the quotation is accepted, the buyer proceeds with payment.
809:If the seller cannot fulfill the requirements:
811:- Seller rejects the request.
817:Painting Work must support custom quotations.
906:- Payment Rejected.
927:- Pending Seller Approval.
928:- Accepted.
929:- Rejected.
930:- Quotation Pending.
931:- Quotation Submitted.
932:- Quotation Accepted.
933:- Quotation Rejected.
952:- Return Rejected.
979:When the buyer opens an order, the application should display detailed order information, including:
988:- Quotation details.
999:- An accepted order may allow payment.
1000:- A rejected order may only allow viewing or archival.
1012:- View pending approval requests.
1017:- Accept or reject requests.
1018:- Submit quotations.
1025:For completed, cancelled, or rejected orders, the seller should generally have read-only access to the relevant order information.
1045:- Painting quotations.
1058:Whenever a buyer submits an order request, bulk order request, customization request, or quotation request that requires communication with a seller, the system should automatically generate a dedicated conversation/group for that specific order.
1071:4. They can discuss requirements, customization, quotations, and fulfillment.
1076:The exact retention period should be configurable.
1080:When an order is closed, cancelled, rejected, or otherwise reaches a state where further communication is no longer required:
1106:- Quotation discussions.
1180:When a buyer selects a category, the application should display eligible service providers.
1234:When the buyer selects a chat, the relevant order conversation should open.
1311:The seller can request approval for one or more of the seven categories.
1313:## 16.2 Admin Approval Process
1318:2. System marks the vendor as pending approval.
1323:7. Admin approves or rejects the vendor.
1324:8. Admin may approve selected categories while rejecting others.
1325:9. Seller receives the approval result.
1330:A vendor requests approval for all seven services but is eligible only for Stitching, Madh Work, and Jute Bag.
1332:The Admin should be able to approve those three categories and reject the remaining four.
1343:- Accepted orders.
1344:- Rejected orders.
1425:- Request review and quotation settings.
1445:- Pricing and quotation configuration.
1456:- Pending approval.
1457:- Accepted.
1458:- Rejected.
1459:- Quotation pending.
1470:When the seller opens an order, the detailed order information should be displayed.
1484:- Discuss quotations and customization requirements.
1492:When the seller selects an individual rating, the system should display:
1572:- Pending vendor approvals.
1574:- Rejected vendors.
1593:- Reject vendors.
1595:- Reject individual service categories.
1611:- Review approval-based customer requests where applicable.
1708:11. Admin approves or rejects the vendor or individual categories.
1709:12. System updates the approval status.
1712:If approved:
1716:If partially approved:
1720:If rejected:
1722:- Seller cannot operate the rejected categories.
1723:- The system should show the rejection status and applicable reason.
1727:# 19. Quotation and Approval-Based Request Workflows
1731:They require seller review and approval before the buyer can proceed.
1741:The general quotation workflow should be:
1751:9. Seller accepts or rejects it.
1753:If rejected:
1755:- Request status becomes Rejected.
1758:- The request follows the configured rejection/closure workflow.
1760:If accepted but quotation is required:
1762:- Seller prepares a quotation.
1763:- Seller submits the quotation.
1764:- Buyer receives the quotation.
1766:- Buyer can accept or reject the quotation.
1767:- If accepted, payment becomes available.
1768:- If rejected, the request follows the configured revision or closure workflow.
1770:If accepted and no separate quotation is required:
1787:- Seller accepted the request.
1788:- Seller rejected the request.
1789:- Quotation received.
1790:- Quotation updated.
1804:- New vendor registration approval result.
1809:- Quotation acceptance/rejection.
1819:- Vendor approval request.
1840:8. Customization-based orders must not proceed to payment before the required approval.
1841:9. Quotation-based orders must not proceed to payment before the buyer accepts the quotation.
1842:10. Direct purchase products can proceed without customization approval when configured accordingly.
1878:- Admin rejection.
1879:- Partial category approval.
1899:- Seller rejection.
1900:- Quotation rejected.
1901:- Quotation expired, if expiration is configured.
1921:- Payment rejected.
1927:- Seller rejects the request.
1933:- Return request rejected.
1985:- Vendor approval.
1986:- Partial service approval.
1987:- Vendor rejection.
2002:Each flowchart must include the buyer journey, seller journey, validation, approval/rejection, payment, order fulfillment, and completion.
2012:- Acceptance/rejection.
2013:- Quotation creation.
2014:- Quotation approval/rejection.
2040:- Payment rejection.
2088:- Assignment acceptance.
