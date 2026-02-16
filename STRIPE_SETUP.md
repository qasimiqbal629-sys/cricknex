# Stripe Payment Integration Setup Guide

## Overview
Your CrickBuz application now has a complete Stripe payment integration for processing membership fees.

## Environment Variables Setup

### Backend (.env file in backend.crickbuz/)
Add your Stripe secret key:
```
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key_here
```

### Frontend (.env file in frontend/)
Add your Stripe publishable key:
```
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
```

## How to Get Stripe Keys

1. Go to [Stripe Dashboard](https://dashboard.stripe.com/)
2. Create an account or log in
3. Navigate to "Developers" > "API keys"
4. Copy the "Publishable key" (starts with `pk_test_`) for frontend
5. Copy the "Secret key" (starts with `sk_test_`) for backend

## Features Implemented

### Frontend (PaymentCard.tsx)
- ✅ Stripe Elements integration
- ✅ Payment form with card input
- ✅ Loading states and error handling
- ✅ Success/failure notifications
- ✅ Responsive design
- ✅ Dark mode support
- ✅ Modal integration

### Backend (userController.js)
- ✅ Payment Intent creation endpoint
- ✅ Amount validation
- ✅ Environment variable usage
- ✅ Error handling
- ✅ Automatic payment methods

## How It Works

1. User clicks "Pay Now" button for a player
2. Frontend requests payment intent from backend
3. Backend creates Stripe payment intent with amount
4. Frontend displays Stripe payment form
5. User enters card details and submits
6. Stripe processes payment
7. On success, player record is updated with payment status

## Testing

### Test Card Numbers (Stripe Test Mode)
- **Success**: 4242 4242 4242 4242
- **Decline**: 4000 0000 0000 0002
- **Insufficient funds**: 4000 0000 0000 9995

Use any future expiry date, any 3-digit CVC, and any postal code.

## Security Features

- ✅ Environment variables for API keys
- ✅ Server-side payment intent creation
- ✅ No sensitive data stored in frontend
- ✅ Stripe's secure payment processing

## Troubleshooting

### Common Issues

1. **Payment form not showing**
   - Check if Stripe keys are correctly set in .env files
   - Verify network requests in browser dev tools
   - Check console for JavaScript errors

2. **Payment fails**
   - Verify backend endpoint is working
   - Check Stripe dashboard for payment attempts
   - Ensure test card numbers are used in test mode

3. **Environment variables not loading**
   - Restart both frontend and backend servers after adding .env variables
   - Ensure .env files are in correct directories

## Next Steps

1. Replace test keys with live keys for production
2. Add webhook handling for payment confirmations
3. Implement refund functionality if needed
4. Add payment history tracking

## Support

If you encounter any issues:
1. Check browser console for errors
2. Check backend logs
3. Verify Stripe dashboard for payment attempts
4. Ensure all environment variables are set correctly