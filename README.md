# new-all<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>My App Dashboard</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background-color: #f6f8fc;
    color: #1a458b;
    margin: 0;
    padding: 0;
  }
  .main-title {
    text-align: center;
    font-size: 1.6em;
    font-weight: bold;
    margin: 22px 0 0 0;
    color: #182c61;
  }
  .profile-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #e1e7f5;
    margin: 22px auto 0 auto;
    max-width: 980px;
    border-radius: 10px;
    padding: 12px 32px;
    font-size: 1.08em;
    font-weight: 600;
  }
  .product-display {
    margin: 16px auto;
    max-width: 900px;
    background: #fff;
    border: 2px solid #2f67ca;
    border-radius: 8px;
    text-align: center;
    padding: 24px 0;
    font-weight: 600;
    font-size: 1.15em;
  }
  .dashboard {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 22px;
    margin: 28px auto 0;
    max-width: 1050px;
  }
  .folder-card {
    background: #e6f2ff;
    border: 2px solid #2f67ca;
    border-radius: 8px;
    width: 215px;
    min-height: 60px;
    font-weight: 600;
    color: #2f67ca;
    text-align: center;
    padding: 20px 10px;
    cursor: pointer;
    user-select: none;
    transition: background-color 0.2s, color 0.2s;
    box-shadow: 0 2px 12px #7da9f54a;
    font-size: 1.08em;
  }
  .folder-card:hover {
    background-color: #2f67ca;
    color: #fff;
  }
  /* Subpage / Service list style */
  .service-page {
    max-width: 650px;
    margin: 30px auto 0 auto;
    padding: 26px 18px;
    background: #ffffff;
    border: 2px solid #2f67ca;
    border-radius: 12px;
    box-shadow: 0 2px 18px #cfdced60;
    display: none;
  }
  .service-title {
    text-align: center;
    font-size: 1.25em;
    font-weight: 700;
    color: #1a458b;
    margin-bottom: 18px;
    border-bottom: 2px solid #e1e7f5;
    padding-bottom: 8px;
  }
  .services-list {
    margin: 0 0 15px 0;
    padding: 0;
    list-style: none;
    text-align: left;
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    justify-content: center;
  }
  .services-list li {
    background: #f1f4ff;
    border: 1.5px solid #a5bae2;
    border-radius: 8px;
    padding: 9px 20px;
    font-weight: 600;
    color: #1a458b;
    margin-bottom: 0;
    cursor: pointer;
    transition: background-color 0.23s, color 0.2s;
  }
  .services-list li:hover {
    background: #2f67ca;
    color: #fff;
  }
  form.contact-form {
    max-width: 360px;
    margin: 25px auto 0 auto;
    padding: 18px;
    background: #eef7ff;
    border-radius: 10px;
    border: 1.5px solid #85bbeb;
    font-size: 1.04em;
  }
  form.contact-form label {
    font-weight: 600;
    color: #205081;
    display: block;
    margin-bottom: 8px;
  }
  form.contact-form input, form.contact-form textarea {
    width: 100%;
    padding: 9px;
    margin-bottom: 14px;
    border: 2px solid #85bbeb;
    border-radius: 6px;
    font-size: 15px;
    box-sizing: border-box;
  }
  form.contact-form input:focus, form.contact-form textarea:focus {
    border-color: #3a8ddb;
    outline: none;
  }
  form.contact-form button {
    background-color: #182c61;
    color: white;
    border: none;
    padding: 13px 0;
    font-size: 1.07em;
    font-weight: 700;
    border-radius: 7px;
    width: 100%;
    transition: background-color 0.2s;
    cursor: pointer;
    margin-top: 7px;
  }
  form.contact-form button:hover {
    background-color: #2f67ca;
  }
  .back-btn {
    background-color: white;
    color: #2f67ca;
    border: 2.5px solid #2f67ca;
    font-size: 1.1em;
    border-radius: 12px;
    font-weight: bold;
    padding: 12px 50px;
    box-shadow: 2px 2px 8px #bde1ff;
    text-align: center;
    display: block;
    margin: 28px auto 0 auto;
    width: 210px;
    cursor: pointer;
    transition: background-color 0.18s, color 0.15s;
  }
  .back-btn:hover {
    background-color: #2f67ca;
    color: white;
    box-shadow: 2px 2px 12px #7da9f54a;
  }
  @media (max-width:1000px) {
    .dashboard {max-width:98%;gap:12px;}
    .folder-card {width:180px;}
  }
</style>
<script>
  let currentModule = '';
  let currentService = '';

  const modules = {
    "My E-Commerce": ["Product Listing", "Order Tracking", "Offers", "Customer Service"],
    "My Events & Catering": ["Decoration", "Catering", "Photography", "DJ", "Guest House", "Invitation Cards"],
    "My Couriers & My Rides": ["Courier Booking", "Ride Booking", "Tracking", "Support"],
    "My Job Consultancy & My Services": ["Job Search", "Service Offers", "Consulting", "PG/Hostel", "Rented Rooms"],
    "Recharges & Pay Bills": ["Mobile Recharge", "Electricity Bill", "Water Bill", "DTH Recharge", "Support"],
    "Tours & Travels": ["Book Tour", "Homestay Rooms", "Travel Vehicles", "Train/Bus/Flight Tickets"],
    "Realestate & Constructins": ["Buy", "Sell", "Tolet", "Key", "Construction", "Industry"],
    "Investments & Buseness": ["Gold", "Silver", "Real Estate", "Business Opportunity"],
    "My Franchies & My Michanaries": ["Take Franchise", "Machinery Hire", "Equipment Lease"],
    "Loans & Insurances": ["Loan", "Car", "Bike", "House", "Personal", "Business", "Health Insurance", "Mobile Insurance"],
    "Games & Entertainment": ["Game Center", "Events", "Music", "Streaming"],
    "New App": ["Download App", "Features", "Updates"],
    "My pets and Animals": ["Pet Shop", "Veterinary", "Pet Grooming", "Pet Adoption"],
    "Service & Acceries": ["Home Repair", "Electrician", "Driver", "Car Wash", "Cleaning", "Tailor"],
    "Join My App": ["Sign Up", "Profile"]
  };

  function showDashboard() {
    document.getElementById('dashboard').style.display = 'flex';
    let pages = document.querySelectorAll('.service-page');
    pages.forEach(p => p.style.display = 'none');
    currentModule = '';
    window.scrollTo(0,0);
  }

  function openModule(moduleName) {
    document.getElementById('dashboard').style.display = 'none';
    let pages = document.querySelectorAll('.service-page');
    pages.forEach(p => p.style.display = 'none');

    // Fill service page with correct list
    let servicePage = document.getElementById('servicePage');
    servicePage.style.display = 'block';
    document.getElementById('servicePageTitle').textContent = moduleName;
    let listHtml = '';
    modules[moduleName].forEach(item =>
      listHtml += `<li onclick="openContactForm('${moduleName}','${item}')">${item}</li>`
    );
    document.getElementById('serviceList').innerHTML = listHtml;
    document.getElementById('contactFormWrap').style.display = 'none';
    currentModule = moduleName;
    currentService = '';
    window.scrollTo(0,0);
  }

  function openContactForm(module, service) {
    document.getElementById('servicePage').style.display = 'none';
    document.getElementById('contactFormWrap').style.display = 'block';
    document.getElementById('contactTitle').textContent = `${module} - ${service}`;
    document.getElementById('hiddenModuleService').value = `${module} - ${service}`;
    window.scrollTo(0,0);
  }

  function handleSubmit(event) {
    event.preventDefault();
    const form = event.target;
    const name = form.name.value.trim();
    const email = form.email.value.trim();
    const phone = form.phone.value.trim();
    const message = form.message.value.trim();
    const serviceContext = form.service.value;

    if (!name || !email || !phone || !message) {
      alert('Please fill all fields.');
      return;
    }

    const phoneNumber = '8977143043';
    const msg = `Name: ${encodeURIComponent(name)}%0AEmail: ${encodeURIComponent(email)}%0APhone: ${encodeURIComponent(phone)}%0AService: ${encodeURIComponent(serviceContext)}%0AMessage: ${encodeURIComponent(message)}`;
    window.open(`https://wa.me/${phoneNumber}?text=${msg}`, '_blank');
    form.reset();
    showDashboard();
  }
</script>
</head>
<body>
  <div class="main-title">Mobile App Design<br>My App</div>
  <div class="profile-bar">
    <span>Profile</span>
    <span style="font-weight:500;">Add Cash</span>
  </div>
  <div class="product-display">Add (or) Product Display</div>
  <div class="container">
    <div id="dashboard">
      <!-- Row 1 -->
      <div class="folder-card" onclick="openModule('My E-Commerce')">My E-Commerce</div>
      <div class="folder-card" onclick="openModule('My Events & Catering')">My Events & Catering</div>
      <div class="folder-card" onclick="openModule('My Couriers & My Rides')">My Couriers & My Rides</div>
      <!-- Row 2 -->
      <div class="folder-card" onclick="openModule('My Job Consultancy & My Services')">My Job Consultancy<br>& My Services</div>
      <div class="folder-card" onclick="openModule('Recharges & Pay Bills')">Recharges<br>& Pay Bills</div>
      <div class="folder-card" onclick="openModule('Tours & Travels')">Tours<br>& Travels</div>
      <div class="folder-card" onclick="openModule('Realestate & Constructins')">Realestate<br>& Constructins</div>
      <!-- Row 3 -->
      <div class="folder-card" onclick="openModule('Investments & Buseness')">Investments<br>& Buseness</div>
      <div class="folder-card" onclick="openModule('My Franchies & My Michanaries')">My Franchies<br>& My Michanaries</div>
      <div class="folder-card" onclick="openModule('Loans & Insurances')">Loans<br>& Insurances</div>
      <div class="folder-card" onclick="openModule('Games & Entertainment')">Games<br>& Entertainment</div>
      <!-- Row 4 -->
      <div class="folder-card" onclick="openModule('New App')">New App</div>
      <div class="folder-card" onclick="openModule('My pets and Animals')">My pets and Animals</div>
      <div class="folder-card" onclick="openModule('Service & Acceries')">Service & Acceries</div>
      <div class="folder-card" onclick="openModule('Join My App')">Join My App</div>
    </div>

    <!-- Service page -->
    <div id="servicePage" class="service-page">
      <div class="service-title" id="servicePageTitle">Service</div>
      <ul class="services-list" id="serviceList"></ul>
      <button class="back-btn" onclick="showDashboard()">Back to Dashboard</button>
    </div>

    <!-- Contact Form -->
    <div id="contactFormWrap" class="service-page" style="display:none;">
      <div class="service-title" id="contactTitle"></div>
      <form class="contact-form" onsubmit="handleSubmit(event)">
        <input type="hidden" id="hiddenModuleService" name="service" />
        <label for="nameContact">Name:</label><input type="text" id="nameContact" name="name" required />
        <label for="emailContact">Email:</label><input type="email" id="emailContact" name="email" required />
        <label for="phoneContact">Phone:</label><input type="tel" id="phoneContact" name="phone" required />
        <label for="messageContact">Message:</label><textarea id="messageContact" name="message" rows="4" required></textarea>
        <button type="submit">Send via WhatsApp</button>
      </form>
      <button class="back-btn" onclick="showDashboard()">Back to Dashboard</button>
    </div>
  </div>
  <footer>
    <p style="text-align:center; color:#555; font-size:1em; padding: 12px;">All services & support | WhatsApp: <a href="https://wa.me/8977143043" style="color:#2f67ca;">+91 8977143043</a></p>
  </footer>
</body>
</html>
