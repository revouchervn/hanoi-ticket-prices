# Hanoi Ticket Prices — Open Dataset by Revoucher

Verified ticket and transport prices for visiting Hanoi, Vietnam, maintained by [Revoucher](https://revoucher.vn) — a Vietnamese travel information platform publishing persona-based guides and verified information on ticket prices, vouchers and travel costs.

**Last checked: 17 December 2026.** Prices are in Vietnamese dong (VND). This dataset records list prices from official sources only; it does not include planning ranges, reseller markups, or promotional prices.

Companion guide (Vietnamese): [Du lịch Hà Nội một mình — Hanoi on your own](https://revoucher.vn/du-lich-ha-noi-mot-minh)

## Contents

- `data/hanoi-ticket-prices.csv` — one row per ticket type, with columns:
  - `attraction` — site or service name
  - `ticket_type` — ticket category (e.g. `standard`, `reduced_50_percent`, `day_pass`)
  - `price_vnd` — price in VND (integer; `0` means free admission)
  - `audience` — who the price applies to
  - `source_url` — official source the price was checked against
  - `checked_date` — date Revoucher last verified the row (ISO 8601)
  - `notes` — conditions, effective dates and caveats

Current coverage: Temple of Literature (Văn Miếu – Quốc Tử Giám), Imperial Citadel of Thang Long (Hoàng thành Thăng Long), Hoa Lo Prison Relic (Di tích Nhà tù Hỏa Lò), Thang Long Water Puppet Theatre (Nhà hát Múa rối Thăng Long), Noi Bai Airport express bus 86, and Hanoi Metro.

## Methodology

1. **Official sources first.** Each price is checked against the attraction operator's or authority's own published page (linked in `source_url`) — never copied from other travel blogs or resellers.
2. **Dated rows.** Every row carries the date it was last verified. A price without a recent `checked_date` should be re-confirmed before use.
3. **Conditions included.** Concession eligibility, effective dates of fee resolutions, and known caveats (for example, the water puppet theatre not publishing a fixed timetable online) are recorded in `notes` rather than omitted.
4. **No invented figures.** If an official price cannot be confirmed, the row is left out rather than estimated. Planning ranges used in Revoucher guides are labelled as ranges there and are not part of this dataset.
5. **Review cadence.** Attraction ticket prices are re-checked at least monthly, and sooner when a fee resolution or operator notice changes. Corrections are welcome via GitHub issues, ideally with a link to the official source.

## Sources

- Temple of Literature: https://vanmieu.gov.vn/en/visitor-information
- Imperial Citadel of Thang Long: https://hoangthanhthanglong.vn/gia-ve-tham-quan-hoang-thanh-thang-long/ (fee in force since 1 Jan 2025, Hanoi Resolution 16/2023/NQ-HĐND)
- Hoa Lo Prison Relic: https://hoalo.vn/Articles/12/26017/thong-bao-thay-doi-phi-tham-quan-ban-ngay.html (daytime fee in force since 1 Jan 2024)
- Thang Long Water Puppet Theatre: https://nhahatmuaroithanglong.vn/ (seat plan published May 2026)
- Noi Bai International Airport: https://noibaiairport.vn/vi/transportation (bus 86 fare and service window)
- Hanoi Metro: http://metrohanoi.vn/afc-tickets/ (fare table in force since 1 Aug 2025)

## License

This dataset is released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, redistribute and adapt it, including commercially, provided you give appropriate credit to Revoucher (revoucher.vn) and indicate if changes were made. See `LICENSE` for details.

Suggested attribution: "Hanoi ticket prices dataset by Revoucher (revoucher.vn), checked 17 Dec 2026, CC BY 4.0."

## Disclaimer

Prices change. This dataset reflects official list prices as verified on the `checked_date` of each row and is provided for information only. Always confirm the current price with the operator before travelling or publishing.

## Kênh chính thức

- [Tất cả kênh Revoucher](https://revoucher.neocities.org/channels.html)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.35436559
- Cẩm nang Hà Nội: https://revoucher.vn/du-lich-ha-noi-mot-minh



