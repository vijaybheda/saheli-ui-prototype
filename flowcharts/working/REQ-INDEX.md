# REQ-INDEX (P1 — obligations)
Source: flowchart_requirement_note.md only

15:The platform will connect buyers (customers) with sellers (service providers/vendors) who offer different types of products and customized services.
17:The system will support seven different service categories. Each service category will have its own product listing structure, customization options, ordering process, pricing rules, and service-specific workflows.
19:The platform will support the following primary user types:
28:The platform must support the complete business lifecycle, starting from user registration and vendor approval to product listing, customer requests, quotations, order placement, payments, production/service fulfillment, delivery, order closure, ratings, reviews, and archived conversations.
38:- Every service category must have at least one eligible service provider before a buyer can place a request.
45:- Delivery can be performed by delivery personnel associated with the respective service provider. The platform will not depend on a common third-party delivery service.
46:- Admins will have centralized control over vendors, approvals, users, orders, services, configurations, and platform operations.
54:The Admin will have centralized authority over the entire platform.
76:Admin must have the highest level of permissions, subject to the platform's security and audit policies.
80:The Project Head will manage the overall operational team and supervise the platform's business activities.
96:The Team Leader will manage assigned team members and supervise their activities.
153:The seller must select the applicable service categories during registration.
177:A seller must only be able to operate services that have been approved by the Admin.
181:Delivery personnel will be associated with individual service providers.
183:They will not be common third-party delivery partners.
201:The entire platform will be based on seven primary service categories.
203:Each category must have its own dedicated seller-side configuration and buyer-side purchasing experience.
215:The common marketplace features should be reusable wherever possible, but each category must support its own specific business logic.
223:The Stitching category will support both ready-made products and customized stitching services.
235:The category must support two primary product types.
258:The system must support customer-specific measurement profiles.
295:- The order must not proceed to the payment stage.
306:When a buyer opens a product, the product detail screen must display:
321:The buyer must be able to understand the product's base price and additional customization costs before proceeding.
329:Madh Work will follow a product purchasing and customization model similar to Stitching, but with its own service-specific product categories and configuration.
331:The category will primarily support customized orders.
356:The seller must review the submitted customization request.
360:Madh Work must support quantity-based wholesale pricing.
371:These are illustrative examples. Actual slabs and discounts must be configured by each seller.
379:The buyer must be able to:
387:The seller must receive all uploaded materials and instructions.
391:The buyer must be able to request:
397:Two fulfillment options must be supported:
426:The Parlour category will provide appointment-based services.
428:It must support two types of bookings:
439:Each professional must have:
451:The system must calculate professional availability dynamically.
455:Unavailable professionals and occupied time slots must not be shown as selectable options.
475:The system must prevent two buyers from successfully booking the same professional's unavailable time slot.
477:Availability must be revalidated when confirming the booking.
498:The system must support availability management based on each professional's working schedule and existing bookings.
502:The Parlour category must support a hierarchical service structure.
504:There will be main categories, subcategories, and potentially additional nested subcategories.
545:The exact category structure must be configurable by the Admin and/or authorized service providers.
549:The buyer must be able to select either a single service or multiple services.
560:All selected services must appear in the booking/cart summary.
562:The system must calculate:
570:The system must ensure that the selected services can actually be fulfilled within the selected booking schedule.
576:Both Instant Booking and Scheduled Booking must follow the appropriate confirmation and payment flow.
578:The system must maintain booking statuses, professional assignments, selected services, date, time, and payment information.
586:Mehndi Work will follow a service-booking model similar to Parlour.
588:However, it will have its own service categories, customization options, and availability configurations.
623:Moti Work will primarily support customized service requests.
625:Its workflow will be similar to a quotation-based customized service rather than a simple direct purchase.
638:The buyer must be able to communicate exactly what type of Moti Work is required.
671:The Jute Bag category will support individual purchases, sample purchases, and bulk/wholesale orders.
689:Bulk orders will follow a quotation/request-based process.
705:The system must support seller-configured quantity-based wholesale pricing.
717:The seller must be able to configure different quantity slabs and corresponding per-piece prices.
751:Painting Work will primarily operate through a customized requirement and quotation-based workflow.
753:Most painting orders will require individual assessment by the service provider.
755:The category must support individual and bulk orders.
773:A buyer may request five paintings or ten frames, or provide a specific design requirement that must be fulfilled by the service provider.
779:The seller must be able to access and listen to the audio recording.
817:Painting Work must support custom quotations.
823:The final amount must be agreed upon before payment.
829:Certain features must be consistently supported across all seven service categories wherever applicable.
842:The buyer application must provide a global search feature.
869:The cart must validate product availability, pricing, booking availability, and other relevant conditions before checkout.
875:The platform must support two primary payment methods.
881:The payment process must maintain the appropriate payment status.
896:The system must associate the uploaded payment screenshot with the relevant order.
898:The payment must be treated as pending verification until the applicable payment verification process is completed.
916:The platform must have a comprehensive order management system.
918:Order workflows will differ depending on the service category, but all orders must be managed through a common order lifecycle framework.
922:The system must support different order statuses, including:
961:Not every status will apply to every service category.
963:The system must determine the valid statuses and transitions according to the applicable order type and business rules.
1031:Each order must maintain the configurations relevant to its category.
1060:Each order must have its own separate conversation.
1064:The chat must remain associated with the order throughout its active lifecycle.
1089:Archived conversations and their messages must be retained securely in the backend.
1097:The order chat must support:
1113:The chat must include restrictions to prevent users from bypassing the platform or abusing other users.
1301:Seller registration must collect:
1372:Each of the seven categories must have its own configuration interface.
1529:Delivery personnel must only receive relevant assignments from their associated seller.
1548:The exact financial calculations and reporting rules must be defined separately.
1564:The Admin Portal will be the centralized management interface for the entire platform.
1729:Some services will not follow direct purchasing.
1831:The platform must enforce the following rules:
1836:4. Every order must be associated with the relevant buyer and seller.
1837:5. Every order must have its own unique order ID.
1838:6. Every communication group must be associated with the relevant order.
1839:7. Orders must maintain category-specific information.
1840:8. Customization-based orders must not proceed to payment before the required approval.
1841:9. Quotation-based orders must not proceed to payment before the buyer accepts the quotation.
1843:11. Wholesale pricing must be calculated using seller-configured slabs.
1844:12. Appointment slots must be validated before booking confirmation.
1845:13. The system must prevent double-booking of professionals.
1846:14. Delivery assignments must belong to the associated seller.
1847:15. Buyers must only access their own orders and conversations.
1848:16. Sellers must only access their own orders and relevant conversations.
1849:17. Admin permissions must be controlled through role-based access.
1850:18. Archived conversations must not appear in normal active chat listings.
1851:19. Archived information must remain securely retained.
1852:20. Order actions must be restricted according to the current status.
1853:21. Payment verification must be maintained separately from payment submission.
1860:The system design must explicitly account for failure scenarios.
1952:The complete system must be documented through detailed flowcharts and functional documentation.
1954:The documentation must not be limited to high-level diagrams.
1958:The following flowcharts must be prepared.
2002:Each flowchart must include the buyer journey, seller journey, validation, approval/rejection, payment, order fulfillment, and completion.
2144:The final platform must provide a complete, scalable, multi-service marketplace experience.
2172:The seven service categories must operate independently where their business logic differs, while sharing common platform capabilities such as authentication, product management, orders, payments, chat, notifications, delivery, and reporting.

_…truncated display; full count:_
115
