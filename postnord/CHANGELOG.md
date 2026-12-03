# Osysharp.Carriers.PostNord — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `PostNordAddress` → `PostNordClient.Address` (a class)
  - `PostNordBooking` → `PostNordClient.Booking` (a class)
  - `PostNordBookingResponse` → `PostNordClient.BookingResponse` (a class)
  - `PostNordBookingResult` → `PostNordClient.BookingResult` (a class)
  - `PostNordId` → `PostNordClient.Identifier` (a class)
  - `PostNordIdInformation` → `PostNordClient.IdInformation` (a class)
  - `PostNordLabel` → `PostNordClient.Label` (a class)
  - `PostNordLabelPrintout` → `PostNordClient.LabelPrintout` (a class)
  - `PostNordOpeningHours` → `PostNordClient.OpeningHours` (a class)
  - `PostNordOpeningTime` → `PostNordClient.OpeningTime` (a class)
  - `PostNordParty` → `PostNordClient.Party` (a class)
  - `PostNordPickup` → `PostNordClient.Pickup` (a class)
  - `PostNordPrintout` → `PostNordClient.Printout` (a class)
  - `PostNordReturn` → `PostNordClient.BookedReturn` (a class)
  - `PostNordServicePoint` → `PostNordClient.ServicePoint` (a class)
  - `PostNordServicePointList` → `PostNordClient.ServicePointList` (a class)
  - `PostNordServicePointResponse` → `PostNordClient.ServicePointResponse` (a class)
  - `PostNordStatusText` → `PostNordClient.StatusText` (a class)
  - `PostNordTrackedShipment` → `PostNordClient.TrackedShipment` (a class)
  - `PostNordTrackingInformation` → `PostNordClient.TrackingInformation` (a class)
  - `PostNordTrackingResponse` → `PostNordClient.TrackingResponse` (a class)
  - `PostNordUrl` → `PostNordClient.Link` (a class)
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Carriers.PostNord@1;`, then the calls above.
