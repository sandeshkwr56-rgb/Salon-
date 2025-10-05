# Salon-
npm run build

// Get DOM elements
const bookingForm = document.getElementById('bookingForm');
const bookingsList = document.getElementById('bookings');
const serviceSelect = document.getElementById('service');
const customServiceInput = document.getElementById('customService');

// Show/hide custom service input
serviceSelect.addEventListener('change', () => {
  if (serviceSelect.value === 'custom') {
    customServiceInput.style.display = 'block';
    customServiceInput.required = true;
  } else {
    customServiceInput.style.display = 'none';
    customServiceInput.required = false;
  }
});

// Function to create booking item
function createBookingItem(name, email, phone, service, date, time) {
  const li = document.createElement('li');
  li.classList.add('booking-item');
  li.textContent = `${name} - ${service} on ${date} at ${time} | Email: ${email}, Phone: ${phone}`;

  // Optional: add delete button
  const deleteBtn = document.createElement('button');
  deleteBtn.textContent = 'Delete';
  deleteBtn.style.marginLeft = '10px';
  deleteBtn.addEventListener('click', () => {
    li.remove();
  });

  li.appendChild(deleteBtn);
  return li;
}

// Handle form submission
bookingForm.addEventListener('submit', function(e) {
  e.preventDefault();

  const name = document.getElementById('name').value.trim();
  const email = document.getElementById('email').value.trim();
  const phone = document.getElementById('phone').value.trim();
  const date = document.getElementById('date').value;
  const time = document.getElementById('time').value;
  let service = serviceSelect.value;
  if (service === 'custom') {
    service = customServiceInput.value.trim();
  }

  // Validate service input
  if (!service) {
    alert('Please enter a service.');
    return;
  }

  const bookingItem = createBookingItem(name, email, phone, service, date, time);
  bookingsList.appendChild(bookingItem);

  bookingForm.reset();
  customServiceInput.style.display = 'none';
});
