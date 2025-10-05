# Cuisine Selector

An interactive cuisine selection interface with smooth animations and modern design. Built with Next.js and Framer Motion for delightful user interactions.

## Preview

![Cuisine Selector](./public/cuisine-selector.png)

[Live Demo](https://cuisine-selector.bjornleonhenry.com)

## Features

- **Interactive Selection**: Click to select/deselect multiple cuisines
- **Smooth Animations**: Beautiful Framer Motion animations for all interactions
- **Responsive Design**: Optimized for all devices and screen sizes
- **Modern UI**: Clean, minimalist design with subtle visual feedback
- **Accessibility**: Built with accessibility best practices in mind
- **Performance Optimized**: Lightweight and fast loading

## Tech Stack

- **Framework**: Next.js 15
- **Language**: TypeScript
- **Animations**: Framer Motion
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI
- **Icons**: Lucide React

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/bjornleonhenry/cuisine-selector.git
cd cuisine-selector
```

2. Install dependencies:
```bash
pnpm install
```

3. Run the development server:
```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run ESLint

## Project Structure

```
cuisine-selector/
├── app/                    # Next.js app directory
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Main page
├── components/            # React components
│   ├── ui/               # Reusable UI components
│   └── theme-provider.tsx # Theme context provider
├── cuisine-selector.tsx   # Main cuisine selector component
└── public/               # Static assets
```

## Usage

1. **Select Cuisines**: Click on any cuisine tag to select it
2. **Multiple Selection**: Select as many cuisines as you like
3. **Visual Feedback**: Selected cuisines are highlighted with a different color
4. **Smooth Animations**: All interactions include smooth transitions

## Supported Cuisines

The selector includes 24 different cuisines:
- Mexican, Italian, Chinese, Japanese
- Indian, Greek, French, Spanish
- Turkish, Lebanese, Vietnamese, Korean
- Argentinian, Peruvian, Ethiopian, Nigerian
- German, British, Irish, Swedish
- Danish, Polish, Hungarian, Portuguese

## Customization

To customize the cuisine selector:

1. **Add/Remove Cuisines**: Edit the `cuisines` array in `cuisine-selector.tsx`
2. **Change Colors**: Modify the color scheme in the component styles
3. **Adjust Animations**: Customize animation properties in the Framer Motion components
4. **Update Layout**: Modify the responsive design in the component structure

## Animation Details

The component uses Framer Motion for smooth animations:
- **Spring Physics**: Natural feeling animations with spring physics
- **Layout Animations**: Smooth repositioning when items are selected/deselected
- **Hover Effects**: Subtle hover states for better user feedback
- **Tap Feedback**: Visual feedback on button press

## Deployment

This project is optimized for deployment on Vercel:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Bjorn Leon Henry**
- Website: [bjornleonhenry.com](https://bjornleonhenry.com)
- GitHub: [@bjornleonhenry](https://github.com/bjornleonhenry)

---

Built with Next.js and Framer Motion
