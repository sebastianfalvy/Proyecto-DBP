He hecho cambios al archivo BookingRequest.java organizando todas las solicitudes relacionadas en la clase BookingRequest como registros estáticos públicos, añadiendo las validaciones y campos. También he actualizado los controladores correspondientes (BookingController, PaymentController, ReviewController, CategoryController) y los servicios (PaymentService, ReviewService, CategoryService) para que utilicen estos nuevos registros.

A continuación, se presenta un resumen de los cambios:
1.
BookingRequest.java: Se consolidaron CreateBookingRequest, UpdateBookingStatusRequest, CreatePaymentRequest, CreateReviewRequest, CreateCategoryRequest, CreateServiceRequest y CreateAvailabilityRequest en una única clase contenedora con las anotaciones de Jakarta Bean Validation adecuadas.

2.
BookingController.java: Se actualizó updateStatus para que utilice UpdateBookingStatusRequest.
3.
PaymentController.java: Se refactorizaron PaymentController, ReviewController y CategoryController para usar los nuevos registros DTO en lugar del tipo genérico Map<String, Object>.

4.
PaymentService.java: Se actualizó processPayment para aceptar CreatePaymentRequest.

5.
ReviewService.java: Se actualizó create para aceptar CreateReviewRequest.

6.
CategoryService.java: Se actualizaron create y createService para aceptar CreateCategoryRequest y CreateServiceRequest, respectivamente.
