1.  What I picked

    I focused on accessibility issues in the global header navigation, specifically unclear screen reader labels and weak keyboard focus visibility for icon-only controls.

2. Why it's the highest-impact thing here

    The header navigation is shared across the entire storefront and directly affects product discovery, search, cart access, and menu navigation. During NVDA testing, I noticed that some controls announced with unclear or non-meaningful labels, keyboard focus visibility was weak, and dropdown navigation behavior was difficult to follow consistently.

3.  What I did

    1. Added meaningful aria-label attributes to icon-only controls such as search, cart, and mobile menu buttons
    2. Marked decorative icon images with empty alt text to reduce unnecessary screen reader noise
    3. Added visible keyboard focus styles for navigation actions
    4. Tested the updated behavior using keyboard navigation and NVDA

4. What I'd do next

    1. Audit and improve focus order consistency across dropdown navigation
    2. Improve keyboard interaction behavior inside menus and drawers
    3. Perform a broader accessibility review across the storefront
