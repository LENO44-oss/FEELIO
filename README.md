export function canUseAction(user: User) {
  const today = new Date().toDateString()

  if (user.plan === "premium") return true

  if (user.lastActiveDate !== today) {
    user.actionsToday = 0
    user.lastActiveDate = today
  }

  return user.actionsToday < 1
} FEELIO
