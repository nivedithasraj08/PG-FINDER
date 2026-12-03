# PG-FINDER
PG Finder is a hostel recommendation platform helping college students in Kerala find suitable PGs near their colleges. Students can compare options by location, gender preference, rent, room sharing, food, and facilities. Hostel owners can list and manage their properties, making accommodation searches simpler, faster, and more convenient for all.
import streamlit as st
import pandas as pd

st.set_page_config(
    page_title="CampusStay | Student Stay Finder",
    page_icon="🏡",
    layout="wide",
)

# -------------------------------------------------------------------
# DEMO DATA
# Replace these sample records with verified hostel / PG information.
# Distances and vacancy counts are illustrative, not live data.
# -------------------------------------------------------------------
STAYS = [
    {
        "name": "Green Nest PG",
        "location": "Karyavattom",
        "college": "College of Engineering Trivandrum (CET)",
        "distance_km": 1.2,
        "gender": "Girls",
        "rent": 6500,
        "food": True,
        "vacancies": 3,
        "sharing": "2 sharing",
        "phone": "9876543210",
        "facilities": ["Wi-Fi", "Laundry", "Study area", "Hot water"],
        "description": "A student-friendly PG with meals and basic facilities.",
    },
    {
        "name": "Campus Corner Stay",
        "location": "Sreekaryam",
        "college": "College of Engineering Trivandrum (CET)",
        "distance_km": 2.4,
        "gender": "Boys",
        "rent": 5500,
        "food": False,
        "vacancies": 5,
        "sharing": "3 sharing",
        "phone": "9876543211",
        "facilities": ["Wi-Fi", "Parking", "Laundry"],
        "description": "Budget accommodation with nearby food options.",
    },
    {
        "name": "Scholars Home",
        "location": "Pangappara",
        "college": "College of Engineering Trivandrum (CET)",
        "distance_km": 3.1,
        "gender": "Girls",
        "rent": 8000,
        "food": True,
        "vacancies": 0,
        "sharing": "2 sharing",
        "phone": "9876543212",
        "facilities": ["Wi-Fi", "Food", "Security", "Study area"],
        "description": "A managed student residence. Currently shown as full.",
    },
    {
        "name": "Metro Student Rooms",
        "location": "Ulloor",
        "college": "College of Engineering Trivandrum (CET)",
        "distance_km": 4.6,
        "gender": "Any",
        "rent": 4500,
        "food": False,
        "vacancies": 2,
        "sharing": "4 sharing",
        "phone": "9876543213",
        "facilities": ["Wi-Fi", "Kitchen access", "Laundry"],
        "description": "Simple rooms with shared kitchen access.",
    },
    {
        "name": "CET Ladies Residence",
        "location": "Karyavattom",
        "college": "College of Engineering Trivandrum (CET)",
        "distance_km": 0.8,
        "gender": "Girls",
        "rent": 9000,
        "food": True,
        "vacancies": 1,
        "sharing": "2 sharing",
        "phone": "9876543214",
        "facilities": ["Wi-Fi", "Food", "Security", "Laundry"],
        "description": "A girls-only residence close to the campus.",
    },
    {
        "name": "North Gate Hostel",
        "location": "Sreekaryam",
        "college": "College of Engineering Trivandrum (CET)",
        "distance_km": 1.9,
        "gender": "Boys",
        "rent": 5000,
        "food": True,
        "vacancies": 4,
        "sharing": "3 sharing",
        "phone": "9876543215",
        "facilities": ["Food", "Wi-Fi", "Common room"],
        "description": "Shared student accommodation with meal options.",
    },
]


def money(value):
    return f"₹{value:,.0f}/month"


st.title("🏡 CampusStay")
st.subheader("Find a place to stay near your college")
st.write(
    "Compare student hostels, PGs and homestays by distance, food, "
    "vacancies, rent and facilities."
)
st.info(
    "Project demo: the listings below are sample data. Verify every address, "
    "price, phone number and vacancy with the accommodation provider before relying on it."
)

with st.sidebar:
    st.header("🔎 Find your stay")
    college = st.selectbox(
        "Select college",
        ["College of Engineering Trivandrum (CET)"],
    )
    max_distance = st.slider(
        "Maximum distance from college (km)",
        min_value=0.5,
        max_value=15.0,
        value=5.0,
        step=0.5,
    )
    food_filter = st.selectbox(
        "Food availability",
        ["Any", "Food provided", "No food provided"],
    )
    vacancy_filter = st.checkbox("Show only stays with vacancies", value=True)
    gender_filter = st.selectbox(
        "Accommodation for",
        ["Any", "Girls", "Boys"],
    )
    max_rent = st.slider(
        "Maximum monthly rent (₹)",
        min_value=2000,
        max_value=20000,
        value=10000,
        step=500,
    )
    search_text = st.text_input("Search by stay name or area")

df = pd.DataFrame(STAYS)

filtered = df[
    (df["college"] == college)
    & (df["distance_km"] <= max_distance)
    & (df["rent"] <= max_rent)
].copy()

if food_filter == "Food provided":
    filtered = filtered[filtered["food"]]
elif food_filter == "No food provided":
    filtered = filtered[~filtered["food"]]

if vacancy_filter:
    filtered = filtered[filtered["vacancies"] > 0]

if gender_filter != "Any":
    filtered = filtered[filtered["gender"].isin([gender_filter, "Any"])]

if search_text.strip():
    term = search_text.strip().lower()
    filtered = filtered[
        filtered["name"].str.lower().str.contains(term)
        | filtered["location"].str.lower().str.contains(term)
    ]

# Summary metrics
m1, m2, m3 = st.columns(3)
m1.metric("Matching stays", len(filtered))
m2.metric("Stays with vacancies", int((filtered["vacancies"] > 0).sum()))
m3.metric(
    "Closest matching stay",
    f'{filtered["distance_km"].min():.1f} km' if not filtered.empty else "—",
)

st.divider()
st.subheader("Available stays")

if filtered.empty:
    st.warning("No stays match all your filters. Try increasing the distance or rent limit.")
else:
    sort_by = st.selectbox(
        "Sort results by",
        ["Nearest to college", "Lowest rent", "Most vacancies"],
    )
    if sort_by == "Nearest to college":
        filtered = filtered.sort_values("distance_km")
    elif sort_by == "Lowest rent":
        filtered = filtered.sort_values("rent")
    else:
        filtered = filtered.sort_values("vacancies", ascending=False)

    for _, stay in filtered.iterrows():
        with st.container(border=True):
            left, right = st.columns([3, 1])
            with left:
                st.markdown(f"### {stay['name']}")
                st.write(f"📍 **Area:** {stay['location']}")
                st.write(
                    f"🚶 **Distance:** {stay['distance_km']:.1f} km from {college}"
                )
                st.write(
                    f"🍽️ **Food:** {'Provided' if stay['food'] else 'Not provided'}"
                    f"　 |　 🛏️ **Room:** {stay['sharing']}"
                )
                st.write(
                    f"👥 **Suitable for:** {stay['gender']}"
                    f"　 |　 🟢 **Vacancies:** {stay['vacancies']}"
                )
                st.write(f"**Facilities:** {', '.join(stay['facilities'])}")
                st.caption(stay["description"])
            with right:
                st.metric("Monthly rent", money(stay["rent"]))
                if stay["vacancies"] > 0:
                    st.success("Vacancy available")
                else:
                    st.error("Currently full")
                st.write(f"☎️ {stay['phone']}")

st.divider()
st.subheader("➕ Add an accommodation listing")
st.write("For the project demonstration, a user can submit a new stay listing below.")
with st.form("add_stay_form", clear_on_submit=True):
    c1, c2 = st.columns(2)
    with c1:
        new_name = st.text_input("Stay / hostel name")
        new_area = st.text_input("Area / locality")
        new_distance = st.number_input("Distance from CET (km)", min_value=0.1, max_value=50.0, value=2.0)
        new_rent = st.number_input("Monthly rent (₹)", min_value=0, max_value=100000, value=6000, step=500)
        new_gender = st.selectbox("Accommodation for", ["Girls", "Boys", "Any"])
    with c2:
        new_food = st.checkbox("Food is provided")
        new_vacancies = st.number_input("Number of vacancies", min_value=0, max_value=500, value=1)
        new_sharing = st.selectbox("Room type", ["Single", "2 sharing", "3 sharing", "4 sharing", "Other"])
        new_phone = st.text_input("Contact number")
        new_facilities = st.text_input("Facilities (comma-separated)", placeholder="Wi-Fi, Laundry, Study area")
    new_description = st.text_area("Description")
    submitted = st.form_submit_button("Submit listing")

if submitted:
    if not new_name.strip() or not new_area.strip():
        st.error("Please enter at least the stay name and area.")
    else:
        st.success(
            "Listing details captured for this demo session. "
            "To permanently save listings, connect this form to a database such as SQLite."
        )
        st.json({
            "name": new_name,
            "location": new_area,
            "distance_km": new_distance,
            "rent": new_rent,
            "gender": new_gender,
            "food": new_food,
            "vacancies": new_vacancies,
            "sharing": new_sharing,
            "phone": new_phone,
            "facilities": [x.strip() for x in new_facilities.split(",") if x.strip()],
            "description": new_description,
        })

st.caption(
    "CampusStay student project • Distances, prices and vacancies in this prototype "
    "are illustrative. A production version should use verified listings and a database."
)